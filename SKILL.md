---
name: ffdec-patcher
description: "Use JPEXS Free Flash Decompiler (FFDec) CLI to decompile, modify, and repack SWF files. For: modifying SWF ActionScript, removing splash/loading screens, patching game logic, fixing API endpoints in Flash games, patching embedded binary data. Keywords: SWF, Flash, FFDec, ActionScript, AS3, decompile, patch, modify, 4399, Flash game, DefineBinaryData, ExternalInterface."
---

# FFDec SWF Patcher

Use JPEXS Free Flash Decompiler CLI (`ffdec-cli.jar`) to programmatically decompile, edit, and rebuild SWF files without opening the GUI.

## Prerequisites

FFDec must be installed. Default path on Windows: `C:\Program Files (x86)\FFDec\`

```bash
# Verify installation
java -jar "/c/Program Files (x86)/FFDec/ffdec-cli.jar" -help
```

## Core Workflow

### Step 1: Backup Original SWF

Always create a backup before patching:

```bash
cp "path/to/original.swf" "path/to/original_backup.swf"
```

### Step 2: Understand the SWF Structure

Many Flash games use a **platform SWF** that embeds the actual game binary as `DefineBinaryData`. The platform SWF handles login, ads, and initialization, then loads the embedded game binary.

```bash
# List embedded binary data (DefineBinaryData tags)
java -jar "/c/Program Files (x86)/FFDec/ffdec-cli.jar" \
  -export binaryData "<output_dir>" "<input.swf>"
```

Typical structure:
- Character ID 1: `System4399Manager_BaseFile` (config XML)
- Character ID 2: `System4399Manager__4399Gif` (loading GIF)
- Character ID 3: `L4399Main_gamefile` (the actual game engine)

The game binary (characterId=3) is itself a valid SWF with its own scripts, classes, and timeline.

### Step 3: Export Scripts

Use `-selectclass` to export only the classes you need. This is faster and avoids recompilation issues.

```bash
# Single class
java -jar "/c/Program Files (x86)/FFDec/ffdec-cli.jar" \
  -selectclass <fully.qualified.ClassName> \
  -export script "<output_dir>" "<input.swf>"

# Multiple classes (comma-separated, no spaces)
-selectclass com.example.ClassA,com.example.ClassB

# Entire package
-selectclass com.example.+

# All scripts (slower, use only when needed)
-export script "<output_dir>" "<input.swf>"

# P-code (when AS source decompilation fails)
-format script:pcode -export script "<output_dir>" "<input.swf>"
```

**Important:** The `-selectclass` flag must come BEFORE `-export script`.

Output structure: `<output_dir>/scripts/<package/path>/ClassName.as`

### Step 4: Modify the .as File

**Critical rules for editing:**
- Keep all imports intact (even if unused after your changes)
- Don't change method signatures that are called externally
- Null-check any variables you skip initialization for
- Keep the `package { }` wrapper and class structure
- FFDec recompiles ActionScript 3 — avoid complex new language features

### Step 5: Replace Script in SWF

**Method A: `-replace` command (preferred for single-class patches)**

```bash
# Replace a script by class name
java -jar "/c/Program Files (x86)/FFDec/ffdec-cli.jar" \
  -replace "<input.swf>" "<output.swf>" \
  "<fully.qualified.ClassName>" "<modified_script.as>"
```

This recompiles the .as file and replaces the script tag in the SWF. The `<modified_script.as>` must be the full path to the .as file.

**Method B: `-importScript` command (for batch imports)**

```bash
java -jar "/c/Program Files (x86)/FFDec/ffdec-cli.jar" \
  -importScript "<input.swf>" "<output.swf>" "<script_dir>"
```

Note: `<script_dir>` is the directory CONTAINING `scripts/`, not the `scripts/` directory itself.

### Step 6: Replace Embedded Binary Data

For platform SWFs with embedded game binaries:

```bash
# Replace binary data at a specific character ID
java -jar "/c/Program Files (x86)/FFDec/ffdec-cli.jar" \
  -replace "<platform.swf>" "<output.swf>" \
  3 "<patched_game_binary.swf>"
```

The number `3` is the characterId of the DefineBinaryData tag (usually the game engine).

### Step 7: Verify the Patch

Export again from the patched SWF and diff:

```bash
java -jar "/c/Program Files (x86)/FFDec/ffdec-cli.jar" \
  -selectclass <edited.class> \
  -export script "<verify_dir>" "<output.swf>"

diff "<original_script.as>" "<verify_dir>/scripts/.../edited.as"
```

For embedded binaries, extract and decompile the binary to verify:

```bash
# Extract binary
java -jar ... -export binaryData "<verify_dir>" "<patched.swf>"
# Decompile the extracted binary
java -jar ... -export script "<verify_scripts>" \
  "<verify_dir>/3_L4399Main_gamefile.bin" \
  -selectclass "UI.loading.LoadingUI"
```

## Common Patterns

### Pattern 1: Skip Ad/Loading Screen (4399 Platform)

The 4399 platform SWF (`System4399Manager`) has an ad-loading flow. To skip it:

1. Export `prefor.System4399Manager` from the platform SWF
2. In `loadResInfo()`, replace the XML fetch with a direct call:
   ```actionscript
   private function loadResInfo() : void
   {
      this.executeCode();  // was: LoaderManager.loadBytes(this.resInfoUrl, this.loadResInfoHandler)
   }
   ```
3. In `executeCode()`, set all "ready" flags immediately:
   ```actionscript
   this.advEndShow = true;
   this._adStart = true;
   this._bgLoadComplete = true;
   ```
4. In `lastFun()`, call `intoGame()` directly:
   ```actionscript
   private function lastFun() : void
   {
      this.intoGame();  // was: this.hitAd()
   }
   ```
5. In `_cryGameOK()`, call `lastFun()` instead of scheduling via setTimeout
6. Add null-guards for skipped objects: `if(this.adv) { this.adv.disposeAll(); }`

### Pattern 2: Add ExternalInterface Progress Reporting

To report loading progress from the game's LoadingUI to the HTML page:

1. Add import: `import flash.external.ExternalInterface;`
2. In `hide()`, notify the page:
   ```actionscript
   override public function hide() : void
   {
      if(ExternalInterface.available)
      {
         ExternalInterface.call("swfReady");
      }
      super.hide();
   }
   ```
3. In `FTimer()`, report progress after updating the load bar:
   ```actionscript
   this.loadBar.setPer(per0);
   this.loadBar.setText(int(per0 * 100) + "%");
   this.loadBar.setTopText(text0);
   if(ExternalInterface.available)
   {
      ExternalInterface.call("setSwfProgress", per0, text0);
   }
   ```
4. In the HTML page, define the JS callbacks:
   ```javascript
   function setSwfProgress(per, text) { /* update progress bar */ }
   function swfReady() { /* hide loading screen */ }
   ```

**Critical:** If `FTimer` can fire before any loading manager starts (loadState not yet "ing"), the `else { this.hide(); }` branch will trigger `swfReady` prematurely. Fix by adding a guard:
```actionscript
private var startedLoading:Boolean = false;
// In each loading branch:
this.startedLoading = true;
// In else branch:
else if(this.startedLoading) { this.hide(); }
```

### Pattern 3: Change API Endpoint URLs

Search for URL strings in exported AS files:
```actionscript
// Before:
private var url:String = "https://stat.api.4399.com/flash_ctrl_version.xml";
// After:
private var url:String = "../../flash_ctrl_version.xml";  // relative to SWF location
```

**Relative path resolution:** Flash resolves relative URLs from the SWF's location, NOT the domain root. If the SWF is at `/files/gun/game.swf`, then `../files/foo.swf` resolves to `/files/foo.swf`.

### Pattern 4: Change CDN URLs to Local

4399 platform SWFs often hardcode CDN URLs:
```actionscript
// Before:
private var urlCtrl:String = "http://cdn.comment.4399pk.com/control/ctrl_mo_v5.swf?200";
// After:
private var urlCtrl:String = "../files/ctrl_mo_v5.swf";
```

### Pattern 5: Full Platform + Game Binary Patch

For SWFs that embed the game as DefineBinaryData:

```bash
# 1. Extract embedded binary
java -jar ffdec-cli.jar -export binaryData "tmp/bin" "platform.swf"

# 2. Decompile the binary
java -jar ffdec-cli.jar -export script "tmp/scripts" \
  "tmp/bin/3_L4399Main_gamefile.bin"

# 3. Edit scripts...

# 4. Replace script in the binary
java -jar ffdec-cli.jar -replace \
  "tmp/bin/3_L4399Main_gamefile.bin" \
  "tmp/bin/3_patched.bin" \
  "UI.loading.LoadingUI" "tmp/scripts/UI/loading/LoadingUI.as"

# 5. Replace binary in platform SWF
java -jar ffdec-cli.jar -replace \
  "platform.swf" "platform_patched.swf" \
  3 "tmp/bin/3_patched.bin"

# 6. Also replace platform-level scripts if needed
java -jar ffdec-cli.jar -replace \
  "platform_patched.swf" "final.swf" \
  "prefor.System4399Manager" "tmp/System4399Manager.as"
```

## Key Commands Reference

| Command | Purpose |
|---------|---------|
| `-export script <dir> <swf>` | Export AS source |
| `-export binaryData <dir> <swf>` | Export embedded binary data |
| `-export all <dir> <swf>` | Export everything |
| `-replace <in> <out> <id\|class> <data>` | Replace script or binary data |
| `-importScript <in> <out> <dir>` | Batch reimport scripts |
| `-selectclass <class>` | Filter by class name (before `-export`) |
| `-dumpAS3 <swf>` | List all AS3 classes |
| `-dumpSWF <swf>` | List all SWF tags |
| `-compress <swf>` / `-decompress <swf>` | Compress/decompress SWF |
| `-format script:pcode` | Export as P-code instead of AS |

## Troubleshooting

### Script fails to recompile with `-replace`
- Export ALL scripts (not just the modified class) so FFDec has full context
- Use `-importScript` instead (batch import, more tolerant)
- Use `-format script:pcode` to edit P-code (more reliable but less readable)
- Check that removed method calls don't leave dangling references

### `Warning: This feature is EXPERIMENTAL` from `-replace`
- This is normal for script replacement — it usually works
- Verify by exporting the patched SWF and checking the modified class

### Blank screen after patching
- Verify game-start method (`intoGame`) is actually called
- Check that all null-guards are in place for skipped initializations
- Export and diff the patched class to confirm edits took effect

### Null pointer errors in Flash console
- Add null checks for objects initialized in skipped code paths
- Common culprits: `preLoader`, `adv`, `_bgLoader`, `_gifPlayer`, `_barTimer`

### Loading screen disappears immediately
- Check `FTimer` else branch — it calls `hide()` when no manager is loading
- If managers haven't started loading yet, `hide()` fires prematurely
- Add `startedLoading` flag guard (see Pattern 2)

### `eval` redefinition error in browser
- Don't define `function eval()` in the HTML — Flash calls `eval()` via ExternalInterface
- Use a wrapper: `window.eval = function(code) { ... }` or handle it differently

### Embedded binary not patched
- Verify you're replacing the correct characterId (check with `-export binaryData`)
- The binary replacement must happen AFTER script replacement in the binary
- Platform-level scripts and game-binary scripts are in different layers

## FFDec Installation

Download from: https://github.com/jindrapetrik/jpexs-decompiler/releases

- Windows installer: `ffdec_*_setup.exe` (includes GUI + CLI)
- Java requirement: Java 8+ must be installed

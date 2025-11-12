[Watch showcase](https://www.youtube.com/watch?v=QheWe-1PqUM)  


# Basic usage
Use the CLI command `init-film` in any folder to start a new film/video project.  


# Help
Use `init-film --help` or `init-film -h` to show the help screen.  
You can also use this on other commands (ex. `init-film config --help`).  


# Custom folder names
Folder names can't contain spaces (with the exception of the project name). Instead use a `-` or `_`.  


# Configuration
- Use `init-film config set-prefix-visibility <option>` to set the prefix to `visible` (default) or `hidden`.  
- Use `init-film config set-number-style <style>` to set the number style to `default` (1. PROJECT FILES) or `double` (01. PROJECT FILES).  
- Use `init-film config set-separator-style <style>` to set the separator style to `dot` (default), `underscore`, `parenthesis`, or `space`.  
- Use `init-film config set-templates-path` to set the template path to `python` (`.../site-packages/initfilm/templates`) or a custom path (ex. `C:/Users/Spielberg/Videos/templates`). Make sure to <ins>ALWAYS USE FORWARD SLASHES</ins>!  
- Use `init-film config set-proxy-codec` to set the default proxy codec to `h264`, `h264-nvidia`, `h264-amd`, `h264-intel`, `dnxhr`, `prores-proxy` or `prores-lt`.  
- Use `init-film config set-proxy-resolution` to set the default proxy resolution (ex. `1280x720`, `1920x1080`, `3840x2160`, ...).  
- Use `init-film config set-proxy-filename` to set the default proxy filename to `simple` (`FILE_Proxy`) or `extended` (`FILE_Proxy_CODEC_RESOLUTION`).  
- Use `init-film config show` to print the current configuration and the path to the `config.json` file.  


# Templates
Put your template files in the relative template folders (use `init-film config show-config` to show the location).  
Init-Film will automatically detect them and let you select them when creating a new project.  
## Example
If I use the following folder structure:  
```
1. PROJECT FILES
  1. PREMIERE PRO
  2. AFTER EFFECTS
2. ASSETS
  1. LOGOS
  2. GRAPHICS
3. FOOTAGE
4. AUDIO
  1. SFX
  2. MUSIC
5. EXPORT
6. CUSTOM-FOLDER
```
I put the template files in the templates folder like this:  
```
PROJECT FILES
  PREMIERE PRO
    YouTube_Video_Preset.prproj
  AFTER EFFECTS
    Animation_Preset.aep
ASSETS
  LOGOS
    Logo1.png
    Logo2.jpg
  GRAPHICS
    Explosion.mov
    Title.ai
AUDIO
  SFX
    Explosion.wav
    Whoosh.mp3
  MUSIC
    Theme_Song.wav
    Outro_Song.wav
CUSTOM-FOLDER
  Custom_Folder_Template_File.docx
```


# Create proxies
Use `init-film create-proxies <path_to_footage_folder>` to automatically create proxies for your current project.  
Use `--codec or -c` to select a codec preset. (see [supported codecs](#supported-codecs))  
Use `--resolution or -r` to select a resolution. (ex. `1280x720`, `1920x1080`, `3840x2160`, ...)  
Use `--filename or -f` to set the filename to `simple` (`FILE_Proxy`) or `extended` (`FILE_Proxy_CODEC_RESOLUTION`).  
You can also set default values in the [configuration](#configuration) .  

For the script to work properly, you at least need the following folder structure:  
```
1. FOOTAGE
  1. RAW
  2. PROXIES
```
You can also use subfolders:  
```
1. FOOTAGE
  1. RAW
    1. A-CAM
    2. B-CAM
    99. SORT LATER
  2. PROXIES
```
Init-Film will ask you what subfolders you want to transcode.  

## Supported codecs
### Windows
| codec        | hwaccel | vcodec     | acodec | b:v | pix_fmt | other               |
| ------------ | ------- | ---------- | ------ | --- | ------- | ------------------- |
| h264         | auto    | libx264    | copy   | 2M  | yuv420p | -preset verryfast   |
| h264-nvidia  | cuda    | h264_nvenc | copy   | 2M  | yuv420p | -preset p1 -tune ll |
| h264-amd     | auto    | h264_amf   | copy   | 2M  | yuv420p |                     |
| h264-intel   | auto    | h264_qsv   | copy   | 2M  | nv12    |                     |
| dnxhr        | auto    | dnxhd      | copy   | 2M  | yuv420p | -profile:v dnxhr_lb |
| prores-proxy | auto    | prores     | copy   | n/a | yuv420p | -profile 0          |
| prores-lt    | auto    | prores     | copy   | n/a | yuv420p | -profile 1          |

### Linux
| codec        | hwaccel | vcodec     | acodec | b:v | pix_fmt | other                        |
| ------------ | ------- | ---------- | ------ | --- | ------- | ---------------------------- |
| h264         | auto    | libx264    | copy   | 2M  | yuv420p | -preset verryfast            |
| h264-nvidia  | cuda    | h264_nvenc | copy   | 2M  | yuv420p | -preset p1 -tune ll          |
| h264-amd     | auto    | h264_vaapi | copy   | 2M  | nv12    | -hwaccel_output_format vaapi |
| h264-intel   | auto    | h264_vaapi | copy   | 2M  | nv12    | -hwaccel_output_format vaapi |
| dnxhr        | auto    | dnxhd      | copy   | 2M  | yuv420p | -profile:v dnxhr_lb          |
| prores-proxy | auto    | prores     | copy   | n/a | yuv420p | -profile 0                   |
| prores-lt    | auto    | prores     | copy   | n/a | yuv420p | -profile 1                   |

### MacOS
| codec        | hwaccel | vcodec              | acodec | b:v | pix_fmt | other                         |
| ------------ | ------- | ------------------- | ------ | --- | ------- | ----------------------------- |
| h264         | n/a    | h264_videotoolbox   | copy   | 2M  | yuv420p | -preset verryfast -allow_sw 1 |
| dnxhr        | n/a    | dnxhd               | copy   | 2M  | yuv420p | -profile:v dnxhr_lb           |
| prores-proxy | n/a    | prores_videotoolbox | copy   | n/a | nv12    | -profile 0 -allow_sw 1        |
| prores-lt    | n/a    | prores_videotoolbox | copy   | n/a | nv12    | -profile 1 -allow_sw 1        |

Disclaimer: MacOS presets have (for now) only been tested on a VM and an M4 MacBook Pro.  

### Custom codec presets
1. Locate the init-film directory using `init-film config show` (it should show the absolute path at the top).  
2. Open `ffmpeg_presets.json` (should be in the same directory as `config.json`).  
3. Add your custom preset, using the existing as reference.  
4. Custom presets will now be listed in the `--help` pages, and `Select codec` dialog.  

## Hardware acceleration
- [Nvidia support matrix](https://developer.nvidia.com/video-encode-and-decode-gpu-support-matrix-new)  
- [AMD support matrix](https://github.com/GPUOpen-LibrariesAndSDKs/AMF/wiki/GPU%20and%20APU%20HW%20Features%20and%20Support)  
- [Intel support matrix](https://github.com/intel/media-driver?tab=readme-ov-file#decodingencoding-features)  
- MacOS wil automatically use `videotoolbox` if supported.  

### Disclaimer
Hardware acceleration is kinda tricky to test on ALL hardware and ALL platforms.  
It might work, it might not... `¯\_(ツ)_/¯`  
Try to install the right drivers for your hardware and OS (Google/ChatGPT is your friend), or try another video format.  
Especially 10-bit footage could be tricky on older hardware.  


# Copy project title to clipboard
After you have entered the project title, it will automatically get copied to your clipboard.  
On Linux, you may have to install a clipboard manager like [xclip](https://github.com/astrand/xclip) .  
- Debian/Ubuntu based systems: `sudo apt install xclip`  
- Arch/Manjaro based systems: `sudo pacman -S xclip`  
- Fedora based systems: `sudo dnf install xclip`  


# Add shortcut to Windows context menu (right click menu)
- Use `init-film config add-shortcut` to add Init-Film to your Windows context menu.  
- Use `init-film config remove-shortcut` to remove it.  
# SRT to 3D Subtitles Converter (Python)

A Python implementation for converting standard SRT subtitle files to ASS format optimized for HSBS (Half Side By Side) 3D video playback.

## Credits

This is a Python port of the original C# project:
- **Original Project**: [imrayya/SRTto3Dsubtitles](https://github.com/imrayya/SRTto3Dsubtitles)
- **Original Author**: [imrayya](https://github.com/imrayya)
- **License**: MIT License

The conversion logic and formatting specifications are based on the original C# implementation. This Python version provides the same functionality with improved cross-platform compatibility.

## The Problem

When watching 3D movies in HSBS (Half Side By Side) format, standard SRT subtitles appear centered, which can be disorienting and uncomfortable to read. This tool converts SRT files to ASS format with proper positioning for each eye, creating a comfortable 3D subtitle viewing experience.

## Features

- ✅ Converts .srt to .ass for HSBS 3D media
- ✅ Preserves formatting (bold, italic, underline, colors)
- ✅ Smart encoding detection (UTF-8, CP1252, Latin-1)
- ✅ Supports Hebrew and other non-Latin scripts
- ✅ Separate left and right eye subtitle positioning
- ✅ Cross-platform Python implementation

## Requirements

- Python 3.6 or higher
- No external dependencies required (uses only standard library)

## Usage

### Command Line

```bash
python srt_to_3d.py <input_srt_file>
```

### Example

```bash
python srt_to_3d.py "Guardians of the Galaxy-Hebrew.srt"
```

The converted `.ass` file will be created in the same directory as the script with the same base filename.

### Drag and Drop

You can also drag and drop an SRT file onto the Python script in Windows Explorer.

## How It Works

The converter:
1. Reads the SRT file with smart encoding detection
2. Extracts subtitle entries (timestamps, text, formatting)
3. Converts HTML-style formatting tags to ASS format
4. Creates two subtitle layers:
   - **Right eye**: positioned with 192px left margin
   - **Left eye**: positioned with 192px right margin
5. Generates a complete ASS file with proper headers and styles

## Output Format

The generated ASS file includes:
- Script metadata and resolution settings
- Two styles (Right and Left) for HSBS positioning
- Dialogue events with synchronized timing
- Preserved formatting and text styling

## Supported Formatting

- **Bold**: `<b>text</b>` → `{\b1}text{\b0}`
- **Italic**: `<i>text</i>` → `{\i1}text{\i0}`
- **Underline**: `<u>text</u>` → `{\u1}text{\u0}`
- **Colors**: `<font color="#RRGGBB">` → ASS color codes

## Limitations

- Positional data from SRT files is stripped
- Designed specifically for HSBS format (not SBS, OU, or Anaglyph)
- Uses default font (Arial, 16pt) and margins

## File Structure

```
.
├── srt_to_3d.py              # Python converter script
├── README.md                 # This file
├── LICENSE                   # MIT License from original repo
└── ConvertSRTto3DASS/        # Original C# source code
    ├── Converter.cs
    └── ConvertSRTto3DASS.csproj
```

## Compatibility

The converted ASS files work with:
- ✅ VLC Media Player
- ✅ MPC-HC (Media Player Classic)
- ✅ MPV Player
- ⚠️ Plex (may have issues - see original repo notes)

## Example Output

```
[Script Info]
Title: Movie-Name
ScriptType: v4.00+
PlayResX: 384
PlayResY: 288

[V4+ Styles]
Style: Right,Arial,16,&Hffffff,...,192,0,10,0
Style: Left,Arial,16,&Hffffff,...,0,192,10,0

[Events]
Dialogue: 0,0:00:10.00,0:00:12.00,Right,,0,0,0,,Hello World
Dialogue: 1,0:00:10.00,0:00:12.00,Left,,0,0,0,,Hello World
```

## License

MIT License - See LICENSE file for details

This Python implementation maintains the same MIT License as the original project.

## Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest enhancements
- Submit pull requests

## References

- [SSA/ASS Specification v4+](http://www.tcax.org/docs/ass-specs.htm)
- [SRT (SubRip) Specification](https://en.wikipedia.org/wiki/SubRip)
- [Original C# Project](https://github.com/imrayya/SRTto3Dsubtitles)

## Acknowledgments

Special thanks to [imrayya](https://github.com/imrayya) for creating the original converter and sharing it under the MIT License, making this Python port possible.

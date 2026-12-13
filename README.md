# 0 A.D. Map Entity Cleaner

A small Python script that removes entities lying outside the circular playable area of a [0 A.D.](https://play0ad.com/) map. It reads a map `.xml` file (as exported by Atlas), keeps only the entities inside the circle inscribed in the map square, and rewrites the file.

## How it works

1. Reads `map_info.txt` for the XML directory, the XML file name and the map size.
2. Computes the circle's center and radius from the map size (square side minus a 16-unit border).
3. Parses the `<Entities>` section of the XML, one `<Entity>` block at a time, and extracts each position (`x`, `z`).
4. Discards every entity whose distance from the center is greater than or equal to the radius.
5. Rebuilds the XML and **overwrites the original file**.

## Requirements

- Python 3 (standard library only, no dependencies)

## Usage

1. Put `map_info.txt` in the same directory as the script.
2. Edit the three values in `map_info.txt` (see below).
3. **Back up your map file.** The script overwrites it in place.
4. Run:

   ```bash
   python3 correction.py
   ```
## Configuration: `map_info.txt`

The first two lines are comments and are skipped. The next three lines hold the values, directly after the tag, with no space after it:

```
<.XML FILE PATH:>/path/to/directory
<.XML FILE NAME:>example_before.xml
<MAP SIZE(LOWCASE):>giant
```

Only edit the text after the `>`. Do not change the tags.

### Map sizes

| Size       | Square side | Center | Radius |
|------------|-------------|--------|--------|
| tiny       | 512         | 256    | 240    |
| small      | 768         | 384    | 368    |
| normal     | 1024        | 512    | 496    |
| medium     | 1280        | 640    | 624    |
| large      | 1536        | 768    | 752    |
| very large | 1792        | 896    | 880    |
| giant      | 2048        | 1024   | 1008   |

Values are in map units. The size must be written in lowercase exactly as shown.

## Limitations

- **Destructive:** the input file is overwritten, with no backup.
- **Fragile parsing:** the script splits the file on the literal text `Entities` and `</Entity>`, and expects each entity block to have its `<Position>` tag on the fifth line (index 4). XML files with a different layout will break it or be silently misparsed.
- **No validation:** an unknown map size or a malformed `map_info.txt` is not handled gracefully.
- **Hard-coded path style:** `map_info.txt` is read relative to the current working directory at startup.

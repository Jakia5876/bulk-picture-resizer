# Bulk Picture Resizer

A powerful command-line tool for batch resizing images with support for multiple formats and flexible dimension options.

## Features

- **Batch Processing**: Resize multiple images at once
- **Format Support**: JPG, PNG, GIF, BMP, WEBP
- **Flexible Sizing**: 
  - Preserve aspect ratio (default)
  - Force exact dimensions
  - Resize by width or height only
- **Quality Control**: Adjustable compression quality for JPG/WEBP
- **Recursive Processing**: Process subdirectories
- **Progress Tracking**: Real-time feedback with file sizes and reduction percentages
- **Smart Conversion**: Automatic RGBA to RGB conversion for JPEG output

## Installation

```bash
pip install -r requirements.txt
```

## Usage

### Basic Usage

```bash
python bulk_picture_resizer.py <input> <output> [options]
```

### Options

- `--width WIDTH`: Target width in pixels
- `--height HEIGHT`: Target height in pixels
- `--no-preserve-aspect`: Ignore aspect ratio (stretch to exact dimensions)
- `--quality QUALITY`: JPEG/WebP quality 1-100 (default: 85)
- `--format FORMAT`: Output format: jpg, jpeg, png, webp (default: jpg)
- `--recursive`: Process subdirectories recursively

### Examples

#### Resize directory to max 800x600 (preserve aspect ratio)
```bash
python bulk_picture_resizer.py ./photos ./resized --width 800 --height 600
```

#### Resize to exact 500x500 dimensions
```bash
python bulk_picture_resizer.py ./photos ./resized --width 500 --height 500 --no-preserve-aspect
```

#### Resize by width only (height auto-calculated)
```bash
python bulk_picture_resizer.py ./photos ./resized --width 1200
```

#### Convert to WebP with high quality
```bash
python bulk_picture_resizer.py ./photos ./resized --width 1200 --format webp --quality 90
```

#### Process subdirectories recursively
```bash
python bulk_picture_resizer.py ./photos ./resized --width 800 --recursive
```

#### Resize single file
```bash
python bulk_picture_resizer.py input.jpg output.jpg --width 800
```

## Output

The tool provides detailed logging:
- Progress indicators with file counts
- Original and new dimensions
- File size reduction percentages
- Error reporting for failed images

## Requirements

- Python 3.7+
- Pillow (PIL) 10.0.0+

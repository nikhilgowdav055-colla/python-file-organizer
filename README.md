
import argparse
import logging
import shutil
from pathlib import Path

CATEGORIES = {
    "Images": {".jpg", ".jpeg", ".png", ".gif", ".bmp", ".webp", ".svg", ".tif", ".tiff"},
    "Documents": {".pdf", ".doc", ".docx", ".txt", ".rtf", ".odt", ".xls", ".xlsx", ".ppt", ".pptx", ".csv"},
    "Audios": {".mp3", ".wav", ".aac", ".flac", ".ogg", ".m4a", ".wma"},
    "Videos": {".mp4", ".mkv", ".mov", ".avi", ".wmv", ".webm", ".mpeg", ".mpg"},
    "Installers": {".exe", ".msi", ".dmg", ".pkg", ".deb", ".rpm", ".apk"},
}


def category_for(file_path):
    extension = file_path.suffix.lower()

    for category, extensions in CATEGORIES.items():
        if extension in extensions:
            return category

    return "Others"


def unique_destination(destination):
    if not destination.exists():
        return destination

    parent = destination.parent
    stem = destination.stem
    suffix = destination.suffix
    counter = 1

    while True:
        candidate = parent / f"{stem}_{counter}{suffix}"

        if not candidate.exists():
            return candidate

        counter += 1


def organize_directory(target, dry_run=False):
    target = target.expanduser().resolve()

    if not target.exists():
        raise FileNotFoundError(f"Folder does not exist: {target}")

    if not target.is_dir():
        raise NotADirectoryError(f"Not a folder: {target}")

    log_path = target / "file_organizer.log"

    logging.basicConfig(
        filename=str(log_path),
        level=logging.INFO,
        format="%(asctime)s | %(levelname)s | %(message)s",
        force=True,
    )

    counts = {"scanned": 0, "moved": 0, "skipped": 0}

    files = [
        item for item in target.iterdir()
        if item.is_file() and item.name != log_path.name
    ]

    for source in files:
        counts["scanned"] += 1

        category = category_for(source)
        destination_folder = target / category
        destination = unique_destination(destination_folder / source.name)

        try:
            if dry_run:
                print(f"[DRY RUN] {source.name} -> {category}/{destination.name}")
                logging.info("DRY RUN: %s -> %s", source, destination)

            else:
                destination_folder.mkdir(parents=True, exist_ok=True)
                shutil.move(str(source), str(destination))

                counts["moved"] += 1

                print(f"MOVED: {source.name} -> {category}/{destination.name}")
                logging.info("MOVED: %s -> %s", source, destination)

        except OSError as error:
            counts["skipped"] += 1
            print(f"SKIPPED: {source.name} ({error})")
            logging.exception("Could not move %s", source)

    print("\n========== ORGANIZER SUMMARY ==========")
    print(f"Files scanned : {counts['scanned']}")
    print(f"Files moved   : {counts['moved']}")
    print(f"Files skipped : {counts['skipped']}")
    print(f"Mode          : {'Dry run' if dry_run else 'Organize'}")
    print(f"Activity log  : {log_path}")
    print("=======================================")

    return counts


def main():
    parser = argparse.ArgumentParser(
        description="Sort files into folders based on their extensions."
    )

    parser.add_argument("directory", help="Path of the folder to organize")

    parser.add_argument(
        "--dry-run",
        action="store_true",
        help="Preview file movements without changing files"
    )

    args = parser.parse_args()

    try:
        organize_directory(Path(args.directory), dry_run=args.dry_run)

    except (FileNotFoundError, NotADirectoryError, PermissionError) as error:
        parser.error(str(error))


if __name__ == "__main__":
    main()

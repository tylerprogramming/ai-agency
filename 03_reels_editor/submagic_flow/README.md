# Submagic Flow

A [crewAI](https://crewai.com) Flow that sends one video through [Submagic](https://submagic.co) for captions and B-roll, waits for it to finish, downloads the result and files the original away. It makes no LLM calls; every step is a plain HTTP call to the Submagic API (`src/submagic_flow/submagic_project.py`).

## How it works

`src/submagic_flow/main.py` defines `SubmagicFlow`. `kickoff(file_name)` starts it with the name of a file in the upload folder:

1. `upload_video_to_submagic` prints the file and folder.
2. `create_project` uploads the file with `upload_project()` (`POST /v1/projects/upload`, template "Ella", magic B-rolls at 50%) and stores the project id.
3. `wait_for_project_to_finish` polls `GET /v1/projects/{id}` every 30 seconds until the status is `completed` with a `downloadUrl`, and raises on `failed`.
4. `download_video` saves the finished video under the same file name in the download folder.
5. `move_video_to_processed_folder` moves the original from the upload folder to the processed folder.

The three folders are defaults on `SubmagicState` in `main.py`:

- `folder_to_upload_path`: `/Users/tylerreed/files_to_submagic`
- `folder_from_submagic_path`: `/Users/tylerreed/files_from_submagic`
- `folder_processed_submagic_path`: `/Users/tylerreed/files_processed`

Change them to folders on your machine. The processed folder is created if missing; the download folder is not, so create it first or the download step prints an error and the original is still moved.

`crews/poem_crew/` and `tools/custom_tool.py` are leftovers from the crewAI template; the flow does not use them.

## Setup

Everything runs from the parent `03_reels_editor` folder, with its `requirements.txt` (Python 3.10 to 3.13). From the repo root:

```bash
cd 03_reels_editor
pip install -r requirements.txt
echo "SUBMAGIC_API_KEY=your_api_key_here" >> .env
```

`submagic_project.py` calls `load_dotenv()`, which finds that `.env` by walking up from its own folder. No OpenAI key is needed.

## Run

Normally the file monitor starts the flow: `python start_monitor.py` watches the upload folder and calls `kickoff(<file name>)` for each new `.mp4` or `.mov`. See [MONITOR_README.md](../MONITOR_README.md).

To process one file that is already in the upload folder, from `03_reels_editor`:

```bash
python -c "from submagic_flow.src.submagic_flow.main import kickoff; kickoff('my_video.mp4')"
```

That is the same import `file_monitor.py` uses. The usual crewAI commands do not work here:

- `crewai run` (and `uv run kickoff`) calls `kickoff()` with no arguments, and `kickoff(file_name)` has no default, so it stops with `TypeError: kickoff() missing 1 required positional argument: 'file_name'`.
- `python src/submagic_flow/main.py` fails on `from .submagic_project import ...` with `ImportError: attempted relative import with no known parent package`.
- `pyproject.toml` also declares a `plot` script, but `main.py` defines no `plot()`.

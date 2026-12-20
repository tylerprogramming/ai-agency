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

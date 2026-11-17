# 06: A broken basemap and a broken environment

Two unrelated breakages that came from outside the code.

## A. The basemap disappeared

**Symptom:** the explorer's street basemap stopped loading, while the data layers still drew.

**Root cause:** the basemap tile provider began requiring a free API key for its tiles. Nothing in the project had changed.

**Fix:** requested a non-commercial key and added it to the build script, so every future build carries it, not just one output file.

**Lesson:** a self-contained HTML file still depends on outside services. List those dependencies and check them first when something stops rendering.

## B. The project moved and the tools broke

**Symptom:** after the project folder moved into the new Urban Nexus structure, `python` was "command not found" and git reported "not a git repository."

**Root cause:** the virtual environment stored absolute paths to the old location, and version control had not been initialized in a way that survived the move.

**Fix:** rebuilt the environment with uv from the requirements file, and initialized git at the new location. The pipeline scripts themselves needed no changes, because each one finds the project root from its own file location instead of a hard-coded path.

**Lesson:** treat environments as disposable and rebuildable, and write scripts that locate files relative to themselves.

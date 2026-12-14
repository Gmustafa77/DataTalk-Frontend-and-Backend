# Updating the frontend (React visuals)

Your FastAPI server (main.py) serves the *built* app from `frontend/dist`. Copying only `src` changes
nothing in the browser until `dist` is rebuilt; the old dist draws everything with Plotly.

1. Stop the running servers.
2. Replace BOTH folders: `frontend/src` and `frontend/dist`, with the ones in this package.
   (Or replace `src` and run `npm run build`.)
3. Copy the backend files from DataTalk_full_react_ui.zip, if you have not already.
4. Start the backend, open the app and press Ctrl+F5 (hard refresh).

## Check that the React renderer is running
Press F12 and open the Console tab. You should see:
    DataTalk viz: React renderer active (build 2026-12-14c)
If that line is missing, the browser is still loading the old build (wrong folder or cache).
A "chart drawn with Plotly fallback" warning names any chart the React renderer could not draw.

If you use `npm run dev` instead, open the Vite URL (usually http://localhost:5173), not the FastAPI port.

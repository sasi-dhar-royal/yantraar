MindAR — Multi Yantra Image Tracking Project
=========================================

Files in this folder:
- index.html         (MindAR scene that expects targets.mind with multiple targets)
- sih.png            (Image for one of the yantras)
- ramayantra.mind    (Individual Ramayantra target file)
- ramayantra.glb     (3D model for Ramayantra)
- targets.mind       (Combined target file with multiple yantras)
- README.txt         (this file)

What you must do (simple — only 1 step now)
------------------------------------------

1) Serve the folder over a local server and open in your phone/PC browser:
   - Using Python:
     Open a terminal here and run:
       python -m http.server 8000
     Then open http://localhost:8000 in your browser (or http://<your-computer-ip>:8000 from your phone).
   - Or use VS Code Live Server extension (Open folder -> Go Live).

How to test:
- Allow camera permission when prompted.
- Show either the Samrat Yantra or Ramayantra image printed or displayed on another screen.
- When an image is detected, the corresponding 3D model will appear anchored to it, along with information about that yantra.

If detection is poor:
- Good lighting and steady camera help.
- Make sure you're using high-contrast images with clear features.

About the Models:
- Samrat Yantra: The world's largest gnomon sundial at Jantar Mantar, Jaipur
- Ramayantra: Another astronomical instrument from the Jantar Mantar complex

Note: The targets.mind file should contain both yantra images. If you need to regenerate it:
1. Visit the MindAR image target generator: https://hiukim.github.io/mind-ar-js-docs/tools/image-target-generator/
2. Upload both yantra images
3. Download the combined .mind file and replace the existing targets.mind
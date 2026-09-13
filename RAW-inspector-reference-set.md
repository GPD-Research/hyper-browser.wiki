One frame kept in three states, so the RAW inspector's development can be judged against a known reference rather than from memory. All three come from the same Sony ARW: no other capture is involved.

## 1. The RAW file

[GPD03619.ARW](https://raw.githubusercontent.com/wiki/GPD-Research/hyper-browser/samples/GPD03619.ARW) (37 MB) — the camera's own file, untouched. This is what the inspector reads: photosites, a filter pattern, black and white levels, white balance and the camera's colour matrix. The JPEG the camera embedded in it is not used by the developed view.

## 2. Developed in the inspector

![Developed in the RAW inspector](https://raw.githubusercontent.com/wiki/GPD-Research/hyper-browser/samples/GPD03619-developed.jpg)

Saved straight out of the inspector with vibrance at 100 and exposure at +1 EV, AdobeRGB output. Nothing else is applied — no sharpening, no contrast curve, no noise reduction — so the gradients are the sensor's own. Compared with the camera's embedded JPEG the transitions are notably smoother and the colour less pushed; it is also softer, since no sharpening is done.

## 3. Developed, then edited elsewhere

![Developed then edited in a third-party editor](https://raw.githubusercontent.com/wiki/GPD-Research/hyper-browser/samples/GPD03619-developed-and-edited.jpg)

The same developed JPEG taken into a third-party editor. This is the intended workflow: the inspector's job is to hand an editor a clean, honestly developed starting point in a wide gamut, not to be the editor.

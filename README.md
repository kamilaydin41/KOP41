# KOP41 v0.6.0

Experimental category-free waste photo classification. Improves MobileNet top-5 label-to-waste mapping, adds a weighted category vote, low-confidence/unknown fallback, and clearer user guidance.

**Important limitation:** this release still uses general ImageNet MobileNet, not a waste-trained model. It is an experimental mapping improvement, not a genuine TrashNet-trained classifier. The UI avoids presenting low-weight results as reliable.

## Deploy with GitHub + Vercel
Upload these files to the repository root and commit. Vercel should deploy automatically. Static app: Framework Preset Other, no build command, output directory `.`.

Internet is required for TensorFlow.js and MobileNet on first load. Camera access requires HTTPS or localhost.

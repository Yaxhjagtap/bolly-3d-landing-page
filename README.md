# Bolly Shampoo - 3D Interactive Landing Page

This repository contains the submission for the Frontend Development Assignment, featuring a fully responsive landing page with an interactive 3D product model.

## Tech Stack
*   **CMS & Builder:** WordPress, Elementor (Hello Elementor Theme)
*   **3D Rendering:** Google `<model-viewer>` Web Component
*   **Custom Styling:** Inline CSS & Elementor Flexbox Containers

## Custom 3D Implementation
To fulfill the requirement of an interactive 3D product that rotates via cursor on desktop and touch gestures on mobile, I implemented the `<model-viewer>` component. I injected a custom script to digitally paint the raw `.glb` clay model to match the brand's exact purple hex code, while retaining the white pump mechanism. 

```html
<!-- The 3D Container -->
<div style="position: relative; display: flex; justify-content: center; align-items: center;">
  <!-- Purple background glow -->
  <div style="position: absolute; width: 400px; height: 400px; background: radial-gradient(circle, rgba(139,92,246,0.2) 0%, transparent 70%); border-radius: 50%; z-index: 0; pointer-events: none;"></div>

  <model-viewer 
    id="bolly-bottle"
    src="./modelToUsed.glb" 
    alt="Bolly Shampoo 3D Model" 
    camera-controls 
    touch-action="pan-y"
    shadow-intensity="1.5"
    shadow-softness="1"
    environment-image="neutral"
    exposure="1.1"
    camera-orbit="-20deg 75deg 105%"
    orientation="0deg 0deg -15deg"
    style="width: 100%; height: 500px; background-color: transparent; outline: none; z-index: 1;">
  </model-viewer>
</div>

<!-- Material Paint Script -->
<script>
  const viewer = document.querySelector('#bolly-bottle');
  viewer.addEventListener('load', () => {
    try {
      const bodyMaterial = viewer.model.materials[0];
      bodyMaterial.pbrMetallicRoughness.setBaseColorFactor([0.35, 0.15, 0.8, 1]);
      bodyMaterial.pbrMetallicRoughness.setRoughnessFactor(0.3);
      bodyMaterial.pbrMetallicRoughness.setMetallicFactor(0.1);

      if (viewer.model.materials.length > 1) {
         const pumpMaterial = viewer.model.materials[1];
         pumpMaterial.pbrMetallicRoughness.setBaseColorFactor([1, 1, 1, 1]);
      }
    } catch(err) {
      console.log("Material update skipped.");
    }
  });
</script>
How to Import
Install WordPress and the Elementor plugin.

Navigate to Templates > Saved Templates > Import Templates.

Upload the Bolly-Landing-Page.json file included in this repository.
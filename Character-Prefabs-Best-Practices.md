# Sprite Layering
## Characters
Since our characters are rigged, to make sure that sprite layers don't overlap with others, please follow the conventions for... 
**order in layer (subject to change in future)**: 
* HUE 5-15 
* Eva 15-25 
* ONE 25-35
* Attack Dog 15-25 (currently shares the same layer order as Eva, will change in future)

## Backgrounds
Our backgrounds utilize parallax blurring, so it's very important we have set rendering layers. While all background assets are on the "Background" general layer, we utilize sorting layers within that:
1. The immediate background has the Foreground layer
2. The middle ground has the Midground layer
3. The very far background has the Background layer

Keep the ordering within each layer between 0 and 5.
Note that environmental VFX are part of the "TransparentFX" layer, with the "Environmental VFX" sorting layer. 
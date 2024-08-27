The built-in armor texturing implemented differs from vanilla armor textures in a few ways. 

# Resource Location
Firstly, the resource location. Tetratic Armory's built-in rendering has its textures `models/armor` subfolder path of the `textures` folder, armor modules will be under that folder in the same path as the module's item texture (similar to vanilla, which uses `textures/models/armor/[material]_layer_[x]`). For example, say we have a chestplate breastplate module with the name `"basic"` made of a material that would fall under the `"scale"` texture. The path of the item model would be `assets/tetra/textures/item/module/helmet/breastplate/basic/scale.png`. Our path for the texture that will render on the player would be `assets/tetra/textures/**models/armor/**item/module/helmet/breastplate/basic/scale.png`. Another way to describe this is to take the path of the item model, and append `models/armor/` in front of it. 

# Texture Mapping
Secondly, the actual texture mapping. Vanilla armor texturemaps use the basic humanoid texture, which is used for zombies, husks, etc. Unfortunately, this system does not allow for separate leg textures, so I replaced it with 4px wide player skin texture maps. I chose this format because it is already familiar to people, and is easy to get tools for. The outer layer of this is the same as vanilla armor.

# Inner Layer
Thirdly, the texture map contains enough space for two layers, so I have used the inner layer as another layer of armor intended for lining, such as having a chainmail lining with regular iron on the tougher parts. These textures are contained inside the 4px wide player skin texture map as the inner layer alongside the regular armor layer in the same file. Note that this layer does actually render smaller in game. 

# Full Body Rendering
Lastly, the game will try to render the entire texture file for a given piece of armor. This means that if you have a helmet module that has textures where the legs go in the file, those textures WILL show up on the player. This opens up interesting possibilities, while also preventing me from having to write more funky code (but mainly the first reason). However, please keep in mind that leggings render smaller than other armor pieces (this is a vanilla feature that I decided to preserve).

GeckoLib model support is planned for the future, but other stuff needs to be done first.
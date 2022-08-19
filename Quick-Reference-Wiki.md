**Diffusion Settings Reference**
---
Disco Diffusion is complex, and continually evolving with new features.  The most current documentation on on Disco Diffusion settings can be found in the unofficial guidebook:

[Zippy's Disco Diffusion Cheatsheet](https://docs.google.com/document/d/1l8s7uS2dGqjztYSjPpzlmXLjl5PM3IGkRWI3IiCuK7g/edit)

We also encourage users to join the [Disco Diffusion User Discord](https://discord.gg/XGZrFFCRfN) to learn from the active user community.

This section below is outdated as of v2

Setting | Description | Default
--- | --- | ---
**Your vision:**
`text_prompts` | A description of what you'd like the machine to generate. Think of it like writing the caption below your image on a website. | `N/A`
`image_prompts` | Think of these images more as a description of their contents. | `N/A`
**Image quality:**
`clip_guidance_scale`  | Controls how much the image should look like the prompt. | `1000`
`tv_scale` | Controls the smoothness of the final output. | `150`
`range_scale` | Controls how far out of range RGB values are allowed to be. | `150`
`sat_scale` | Controls how much saturation is allowed. From nshepperd's JAX notebook. | `0`
`cutn` | Controls how many crops to take from the image. | `16`
`cutn_batches` | Accumulate CLIP gradient from multiple batches of cuts. | `2`
**Go BIG Settings:**
`go_big` | A boolean to enable Go BIG tiled upscale diffusion. | `False`
`go_big_scale` | The Go BIG multiplier factor | `2`+
`gobig_skip_perent` | Percentage of steps to skip when doing Go BIG tiled diffusion runs. | `85`
`go_big_init` | A path or URL to a Go BIG init image. This will skip the diffusion run. | `None`
`go_big_init_skipresize` | Whether to skip resizing the go BIG init image | `False`
`render_mask` | A alpha mask of areas to diffuse (white), and not diffuse (black) | `None`
**Init settings:**
`init_image` | URL or local path | `None`
`init_scale` | This enhances the effect of the init image, a good value is 1000 | `0`
`skip_steps` | Controls the starting point along the diffusion timesteps | `0`
`perlin_init` | Option to start with random perlin noise | `False`
`perlin_mode` | (`gray`, `color`) | `mixed`
**Advanced:**
`skip_augs` | Controls whether to skip torchvision augmentations | `False`
`randomize_class` | Controls whether the imagenet class is randomly changed each iteration | `True`
`clip_denoised` | Determines whether CLIP discriminates a noisy or denoised image | `False`
`clamp_grad` | Experimental: Using adaptive clip grad in the cond_fn | `True`
`seed`  | Choose a random seed and print it at end of run for reproduction | `random_seed`
`fuzzy_prompt` | Controls whether to add multiple noisy prompts to the prompt losses | `False`
`rand_mag` | Controls the magnitude of the random noise | `0.1`
`eta` | DDIM hyperparameter | `0.5`
`use_vertical_symmetry` | Enforce symmetry over x axis of the image on [`tr_st`*`steps` for `tr_st` in `transformation_steps`] steps of the diffusion process | `False`
`use_horizontal_symmetry` | Enforce symmetry over y axis of the image on [`tr_st`*`steps` for `tr_st` in `transformation_steps`] steps of the diffusion process | `False`
`transformation_steps` | Steps (expressed in percentages) in which the symmetry is enforced | `[0.01]`
`video_init_flow_warp` | Flow warp enabled | True
`video_init_flow_blend` | 0 - you get raw input, 1 - you get warped diffused previous frame  | `0.999`
`video_init_check_consistency` | TBD check forward-backward flow consistency (uncheck unless there are too many warping artifacts) | `False`

<br>

<font size="5">**Model settings**</font>
<hr>

Setting | Description | Default
--- | --- | ---
**Diffusion:**
`timestep_respacing` | Modify this value to decrease the number of timesteps. | ddim100
`diffusion_steps` || 1000
**Diffusion:**
`clip_models` | Models of CLIP to load. Typically the more, the better but they all come at a hefty VRAM cost. | ViT-B/32, ViT-B/16, RN50x4

## Noodle Soup Prompts

To use a term database, simply use one of keys below. 

For example if you wanted beauty adjective, you would write `_adj-beauty_` in your prompt. 

## Terminology Keys

### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Adjective Types
   - `_adj-architecture_` - A list of architectural adjectives and styles
   - `_adj-beauty_` - A list of beauty adjectives for people (maybe things?)
   - `_adj-general_` - A list of general adjectives for people/things.
   - `_adj-horror_` - A list of horror adjectives
### Art Types
   - `_artist_` - A comprehensive list of artists by **MisterRuffian** <font size="2">(<font color="7e87f6">Discord</font> Misterruffian#2891)</font>
   - `_color_` - A comprehensive list of colors
   - `_portrait-type_` - A list of common portrait types/poses
   - `_style_` - A list of art styles and mediums
### Computer Graphics Types
   - `_3d-terms_` - A list of 3D graphics terminology
   - `_color-palette_` - A list of computer and video game console color palettes
   - `_hd_` - A list of high definition resolution terms
### Miscellaneous Types
   - `_details_` - A list of detail descriptors
   - `_site_` - A list of websites to query
   - `_gen-modififer_` - A list of general modifiers adopted from [Weird Wonderful AI Art](https://weirdwonderfulai.art/)
   - `_neg-weight_` - A lsit of negative weight ideas
   - `_punk_` - A list of punk modifier (eg. cyberpunk)
   - ` _pop-culture_` - A list of popular culture movies, shows, etc
   - `_pop-location_` - A list of popular tourist locations
   - `_fantasy-setting_` - A list of fantasy location settings
   - `_fantasy-creature_` - A list of fantasy creatures
### Noun Types
   - `_noun-beauty_` - A list of beauty related nouns
   - `_noun-emote_` - A list of emotions and expressions
   - `_noun-fantasy_` - A list of fantasy nouns
   - `_noun-general_` - A list of general nouns
   - `_noun-horror_` - A list of horror nouns
### People Types
   - `_bodyshape_` - A list of body shapes
   - `_celeb_` - A list of celebrities
   - `_eyecolor_` - A list of eye colors
   - `_hair_` - A list of hair types
   - `_nationality_` - A list of nationalities
   - `_occputation_` A list of occupation types
   - `_skin-color_` - A list of skin tones
   - `_identity-young_` A list of young identifiers
   - `_identity-adult_` A list of adult identifiers
   - `_identity_` A list of general identifiers
### Photography / Image / Film Types
   - `_aspect-ratio_` - A list of common aspect ratios
   - `_cameras_` - A list of camera models *(including manufactuerer)*
   - `_camera-manu_` - A list of camera manufacturers
   - `_f-stop_` - A list of camera aperture f-stop
   - `_focal-length_` - A list of focal length ranges
   - `_photo-term_` - A list of photography terms relating to photos

<br>

## **Easing Function Aliases**
 - Easing Integer: `easeint(st=40, en=1, s=800, fn=cut_easing_fn)` 
 - Easing Float: `easeflt(st=40, en=1, s=800, fn=cut_easing_fn)`
<br><br>
wlsbg(1)

# NAME

wlsbg - Wayland Shader Background

# SYNOPSIS

**wlsbg** <options...> [OUTPUT] SHADER.frag

Displays a shader on specified outputs of your Wayland session with support for complex buffer pipelines.

# OPTIONS

**-h, --help**

	Show help message and quit.

**-v, --version**

	Show the version number and quit.

**-f, --fps** <number>

	Max FPS (Frames per second) limit of the shader.
	If unspecified then the max fps will default to 60.

**-x, --scale** <number>

	Resolution scale of the shader, setting this to a lower number will improve performance.
	If unspecified then the scale will default to 1x.

**-l, --layer** <layer>

	Set the layer to display on, valid types are: background, bottom, top, or overlay.
	Default is background.

**-s, --shared-shader** <path>

	Path to a common shader file containing shared functions/definitions.

**-[0-9], --channel[0-9]** <resource>

	Set the input for a specified channel (0-9) using shader buffer syntax:
	- `b:<path>`: Create shader buffer from fragment shader
	- `t:<path>`: Load texture from image file
	- `v:<path>`: Load video file
	- `a:<path>`: Load audio file
	- `(resources...)`: Nested buffer definitions
	- `tName:<path>`, `bName:<path>`, etc.: Named resources, declared/parsed from left to right

# REQUIRED ARGUMENTS

## **OUTPUT**
	Select an output to configure. Subsequent appearance options will only
	apply to this output. The special value '*' selects all outputs.

## **SHADER PATH**
	Path to the main fragment shader that will be displayed to the output.

# UNIFORMS

**Shaders support these uniforms:**

	- iResolution            = vec3: (width, height, aspect ratio)
	- iTime                  = float: elapsed time (seconds)
	- iTimeDelta             = float: time since last frame
	- iFrame                 = int: frame count
	- iFrameRate             = float: estimated FPS
	- iMouse                 = vec4: mouse state (see below)
	- iMousePos              = vec2: real-time mouse position
	- iDate                  = vec4: (year, month, day, seconds)
	- iChannel0..9           = samplerXX: input channels
	- iChannelResolution[10] = vec3[10]: channel resolutions
	- iChannelDuration[10]   = float[10]: duration in seconds of playback channel

**About iMouse:**

	- iMouse.xy              = Last mouse down position
	- abs(iMouse.zw)         = Mouse position during last button click
	- sign(iMouse.z)         = Whether mouse button is down
	- sign(iMouse.w)         = Whether mouse button is clicked

# SHADER BUFFER SYNTAX

Channels support a powerful syntax for creating complex rendering pipelines:

**Basic resources:**

	- b:buffer.frag        ; Shader buffer from fragment shader
	- t:image.png          ; Texture from image file
	- v:video.mp4          ; Load video file
	- a:audio.mp3          ; Load audio file (512x2 output, 1st row = waveform, 2nd row = spectrum)
	- bBackground:bg.frag  ; Named buffer resource

**Nested buffers:**

	"(t:tex1.jpg b:effect1.frag b:output.frag)"  ; Pipe texture through effect shader

	Last resource will be the output resource for the nested buffer, resources before that will
	be sequentially assigned as channels starting from 0 to 9, any more will cause an error.

**Multi-input buffers:**

	"(t:tex1.jpg b:effect1.frag (t:tex2.jpg b:effect2.frag) b:output.frag)"

**Channel references:**

	"wlsbg -0 tBackground:bg.png -1 (tBackground b:combine.frag b:effect.frag) '*' image.frag"

# SPECIAL CHANNEL INPUTS

Channels can also accept special pre-named resources.

**tKeyboard**

	This resource is a 256x3 pixel texture encoding the current state of the keyboard.
	The states are represented as such:
		- First 256  = Key down [0 or 255]
		- Second 256 = Key just pressed [0 or 255]
		- Third 256  = Key toggled [0 or 255]

Look in the examples directory for more information on how to use these special resources.

# EXAMPLES

See example shaders by visiting the Github at <https://github.com/Sublimeful/wlsbg/tree/master/examples>.

# AUTHORS

Maintained by Jian Qiang Wu (<Qiangwu2000@gmail.com>). For more information about wlsbg development, see
<https://github.com/Sublimeful/wlsbg>.
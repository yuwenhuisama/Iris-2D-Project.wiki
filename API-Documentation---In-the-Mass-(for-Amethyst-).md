APIs of Iris 2D in the mass can be divided into 2 classes – Object API part and Module API part. The Object API includes all the elements of 2D game development including sprite(IrisSprite), bitmap(IrisBitmap), viewport(IrisViewport) and so on. Essentially they are all C++ Classes. The Module API is a collection of functions which only need to offer operation related to Iris 2D itself, render, input/output without object-instantiation. Essentially they are all C++ Static Class Functions.

**Notice: in class definition, all the parameters labeled as property can be accessed through accessor with SetXXX()/GetXXX().**

> The Object API includes classes as follow:

<table>
   <tr>
      <td>Class</td>
      <td>Function</td>
   </tr>
   <tr>
      <td>IrisApp</td>
      <td>Control all the key data and work of Iris 2D program including D3D Device, D3Dinput Device, operation of Initializing of Iris 2D program and so on.</td>
   </tr>
   <tr>
      <td>IrisSprite</td>
      <td>The sprite class of Iris 2D, is the core of Iris 2D, also the coer of 2D game. All the elements displayed on the screen is sprites. Every sprite in Iris 2D are maintained in Viewport.</td>
   </tr>
   <tr>
      <td>IrisBitmap</td>
      <td>The bitmap class of Iris 2D, achieved through GDI+ inside, while ahieving the render of IrisSprite combined with DirectX’s texture, can operate graphs in game in pixel-level.</td>
   </tr>
   <tr>
      <td>IrisViewport</td>
      <td>The viewport class of Iris 2D. What is called viewport is to render sprite in an area of window but do no influnce on other sprites. There can be a plurality of viewports in Iris 2D, and sprite will be set in the global viewport if it is not be set in an explicit viewport defaultly. And all the viewports in Iris 2D are maintained through a list.</td>
   </tr>
   <tr>
      <td>IrisColor</td>
      <td>The color class of Iris 2D which supports 32 bit color of ARGB format, is the structure data of Iris 2D’s color.</td>
   </tr>
   <tr>
      <td>IrisFont</td>
      <td>The font class of Iris 2D, is the structure data of Iris 2D’s font, used to draw string in IrisBitmap.</td>
   </tr>
   <tr>
      <td>IrisPlane</td>
      <td>The plane class of Iris 2D (under development).</td>
   </tr>
   <tr>
      <td>IrisRect</td>
      <td>The rect class of Iris 2D, is the data structure describing any area in window in Iris 2D.</td>
   </tr>
   <tr>
      <td>IrisTilemap</td>
      <td>The tilemap class of Iris 2D (under development).</td>
   </tr>
   <tr>
      <td>IrisTone</td>
      <td>The tone class of Iris 2D uesd in the tone balance of appearance.</td>
   </tr>
   <tr>
      <td>IrisWindow</td>
      <td>The basic class of Iris 2D used to draw window in game (under development).</td>
   </tr>
</table>

> The Module API includes classes as follow:

<table>
   <tr>
      <td>Module</td>
      <td>Function</td>
   </tr>
   <tr>
      <td>ModuleIrisGraphics</td>
      <td>Offer operation as control the update of render, get window’s handle and so on in Iris 2D program.</td>
   </tr>
   <tr>
      <td>ModuleIrisInput</td>
      <td>Offer operation as contrl the update of input buffer, get the judgement information of former input and so on in Iris 2D program.</td>
   </tr>
   <tr>
      <td>ModuleIrisAudio</td>
      <td>Offer operation as control the audio playing in Iris 2D program.</td>
   </tr>
</table>

**[Back To Navigation](https://github.com/yuwenhuisama/Iris-2D-Project/wiki)**
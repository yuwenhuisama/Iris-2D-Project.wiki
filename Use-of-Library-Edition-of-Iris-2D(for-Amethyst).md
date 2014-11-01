Firstly, we should download the library edition of Iris 2D from the project of Iris 2D’s hosting homepage, and we at least need these 4 files: fmodex.dll, Iris 2D Amethyst-Potato(API).dll, Iris 2D Amethyst-Potato(API).lib, Iris 2D Library.h(usually in the dll folder).  

Before we use Iris 2D you need to create a new C++ project, and copy these 4 files to the main directory of your project to ensure the compiler environment can find them. If necessary, Iris 2D Library.lib should be pre-compiled(for Visual Studio users):  

> \#include “Iris 2D Amethyst-Potato(API).h”  
> \#pragma comment(lib, “Iris 2D Amethyst-Potato(API).lib”)
	
As the development of Iris 2D is based on window program, the structure of your program may look like as follow:  

> //… 
> IIrisApp* app;  
> bool Display(){  
> 　　//…  
> 　　while(app->IsRunning()){  
> 　　　　IrisGraphicsUpdate();  
> 　　　　IrisInputUpdate();  
> 　　　　// game logic、game render  
> 　　}  
> 　　return true;  
> }  

> // Windows program entry  
> int WINAPI WinMain(HINSTANCE hInstance,  
> 　　HINSTANCE prevInstance,  
> 　　PSTR cmdLine,  
> 　　int showCmd){  
> 　　app = GetIrisApp();  
> 　　app->Init(hInstance, 800, 600, Display, L"My Iris App");  

> 　　app->Run();  
> 　　app->Release();  
> }  

Firstly, we get a pointer of object of IrisApp through function of GetIrisApp(), a unique singleton object that exists during the running of Iris 2D program and is used to control and visit any part of Iris 2D program. Any operation of calling of GetIrisApp() can just return the same pointer of a IrisApp object.  

Then through the pointer of IrisApp gained, we call the Init function of it to initialize data of game’s window - particular parameters’ explanation are recorded in the API Documentation – and return false if oparation of initializing failed.  

After initializing, we call Run() function enter the main loop of game.  

The main loop, is the calling of the Display function transferred to Init() function as a parameter before whose returned value is type of bool and parameters are none. In word, the main loop of Iris 2D game is this Display function where all the game render, game logic proccess are handled. Further more, IrisApp can call the Display function only 1 time, Iris 2D will complete running and exit if we don’t set the “real loop” in Display function, so we are supposed to add a loop manually as follow:  

> while(app->IsRunning()){  
> 　　IrisGraphicsUpdate();  
> 　　IrisInputUpdate();  
> 　　// game logic、game render  
> }  

Particular explanation of IrisGraphicsUpdate function and IrisInputUpdate function are recorded in the API Documentation.  

At last, we exit the main loop of game and call the Release function of app to release all the related resource.
Thus a complete Iris 2D program have been completed, then what we should do is the coding of game itself.  

**[Back To Navigation](https://github.com/yuwenhuisama/Iris-2D-Project/wiki)**
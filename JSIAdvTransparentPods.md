**Warnings**: This module is still being developed.     
**Having sfr's original transparent pod module or the old RasterPropMonitor JSITransparentPod module installed and configured on any objects within your world will cause visual artifacts.**     

This module will make your pod transparent, i.e. it will be possible to see what's going on inside while you're looking from the outside. It is now supplied as a separate DLL and download/install option to the full RPM package. This is so that you can choose to only use the JSIAdvTransparentPods without having to install all of the rest of RPM or vice versa.   

The changes from the old module have resulted in greater performance but still come at a cost. This module will work alongside the new KSP 1.1+ Stock IVA overlay feature, when the stock feature is turned on JSIAdvTransparentPod switches itself off and switches itself back on again when the stock feature is turned off.   
The advantages of using this module over the stock overlay feature are:   
* Any part/s with this module configured will ALWAYS show their IVA(unless the user toggles it to OFF or AUTO mode).   
* Through the LoadedInactive setting, IVAs will show for ALL loaded parts that have JSIAdvTransparentPod module, not just the active vessel (stock feature only turns on all the IVAs on the active vessel). 
* You can configure and swap shaders on the windows so they appear transparent or opaque and you can have window-like shaders and see the internals (stock feature does not allow this).  
* Internals are visible in the Editor (SPH/VAB), however due to the way cameras are setup in the editor the DepthMask Shader/meshes are disabled in the editor so for parts that have JSIAdvTransparentPods you will see the whole internal overlayed over the external when you turn TransparentPod = ON in the editors. 

This module also comes with a config file located in /GameData/JSI/JSIAdvTransparentPods/Plugins/Config.cfg It has two global parameters:
* **DebugLogging** - Will turn on some log debug messages if set to true (with a big performance hit).
* **LoadedInactive** - If set to True it will turn on JSIAdvTransparentPod functionality for all loaded vessels (not just the active vessel). If set to False JSIAdvTransparentPod will only function on configured parts that are part of the active vessel. Planned development (future versions) - add a GUI to allow toggling of these parameters in game, but for now they must be set manually before starting the game.

The module strictly speaking requires no configuration:   
```   
MODULE   
{   
    name = JSIAdvTransparentPod   
}   
```   

ModuleManager configuration (example):   
```    
@PART[CRY-0300Freezer]:FOR[DeepFreeze]:NEEDS[JSIAdvTransparentPods]       
{         
	MODULE         
	{         
		name = JSIAdvTransparentPod	         				
	}         
}         
```   

There are several optional parameters to control its auxiliary function -:   
* **transparentTransforms** -- A '|'-separated list of transforms that need to have their shader changed. This list is empty by default, if you give no transform names, no shader flipping will be performed, See example TWO below for how to set up your model to support transparentTransforms such as windows correctly.    
* **transparentShaderName** -- The shader to substitute. Defaults to "Transparent/Specular".   
* **opaqueShaderName** -- Empty by default. If this is given, instead of restoring the original shaders when the pod needs to go to a non-transparent shader, the given named shader will be used.   
* **restoreShadersOnIVA** -- Defaults to true. If true, shaders changed by transparentTransforms will be returned to original state when the user goes IVA. 
* **transparentPodDepthMaskShaderTransform** * -- Empty by default. If this is given, instead of turning ALL meshes with DepthMask shader on and off in the Internal model, ONLY children of this Transform will have their DepthMask mesh shaders turned on and off when you toggle Transparent Pod setting on and off. When you Toggle the stock overlay feature on all the meshes in this transform (and it's children) will be disabled and re-enabled when you toggle the stock overlay feature off. Make sure any model/mesh with DepthMask Shader is set to 'Kerbals' layer in unity.    
* **stockOverlayDepthMaskShaderTransform** * -- Empty by default. If this is given when you toggle the Stock Overlay feature on, all children with DepthMask shader of this Transform will be enabled. When you toggle the stock overlay feature off all children of this Transform will be disabled. Make sure any model/mesh with DepthMask Shader is set to 'Kerbals' layer in unity.     
* **disableLoadingInEditor** -- Defaults to false. If true, pod transparency is disabled in the VAB and SPH. Note that this can lead to odd looking parts in the editor, so it should not be used unless it provides a significant performance improvement.   
* **transparentPodSetting** -- Defaults to 'ON'. Other valid options are 'OFF' and 'AUTO'. Controls the behavior of transparent pods in the editor and during flight; can be changed in the editor and in flight by right-clicking the part.   
* **distanceToCameraThreshold** -- Defaults to 50 and a maximum range of 200. Determines the distance from the camera to an inactive vessel at which point RPM stops drawing the IVA.   

The last three settings are performance tuning options. disableLoadingInEditor is a big-hammer approach that outright disables the transparency feature in the VAB (or SPH) to help computers that are having a difficult time rendering transparent pods. It has to be set per-pod, although there is the Module Manager patch JSI/JSIAdvTransparentPods/DisableTransparencyInEditor.cfg.noload can be used to automatically apply the setting to every pod - simply remove the ".noload" from the end of the name.   

transparentPodSetting is a three-way option that can be changed in-game to adjust behavior of transparent pods. When set to 'ON' (the default), transparent pods automatically render their IVA any time they are closer than the distance in distanceToCameraThreshold (in meters). When the pod setting is 'AUTO', transparent pods are shown whenever the mouse hovers over the pod, or when the pod is the reference part of the current craft. When set to 'OFF', transparent pods are not rendered. These options apply per-part, so you can select certain parts to always render (like high-visibility cupolas), while other parts can be set to 'AUTO' or 'OFF' as you see fit.   
   
Other caveats:

Having sfr's original transparent pod module or the old JSITransparentPod module installed and configured on any objects within your world will cause visual artifacts.     
   
A capsule properly designed for transparency must fit these criteria:   
   
* IVA and the outer model should match up strictly, which is apparently not the case for most pods. Props should not poke through the walls. (Unless they're using JSISelectivelyVisibleProp, at least.)      
* Props should not contain flat mesh colliders -- such objects when seen with a world-space camera cause Unity to spam error messages and cause a sharp drop in performance.      
* External windows must be specified as a transform of their own, so that their transparency can be manipulated if you so desire.      
* Windows must appear transparent (at least partially, or there's no point) with one shader and opaque with another shader. For example, they can have a texture with an alpha layer on the windows, and use KSP/Diffuse for opaque state while using KSP/Alpha/Translucent for transparent state. You can pick any pair of shaders, or even use one shader for transparent state and multiple others for opaque state, as long as this condition is satisfied, though.   
* You can specify transforms for internal windows in the transparentTransforms field and have their shaders swapped the same as the external windows. The transforms must each be uniquely named and if you have multiple windows then it is recommended you merge their meshes into one transform for each part, internal, shader overlay. JSIAdvTransparentPods will only find and process the first occurrence of each transformname on each model.      
* The transparentTransforms field needs to be specified, or the windows will not properly switch to opaque if the user turns OFF the Transparent Pod feature via the right-click menu.   
* If you are using transparentTransforms for windows you need to include a mesh for windows on your external Part (set to opaque shader initially) else users that don't have JSITransparentPods installed won't see any windows (or internal). You then need to include a second copy of the windows on your depthmask shader overlay (but also with opaque shader set initially, not the DepthMask shader!) and you need to offset these window meshes so the are slightly outside the external part windows (on top of them).   
* You need to add a copy of your external mesh onto your IVA with gaps in this mesh where you want your windows or where you want the user to see into your IVA from the outside. This mesh must be assigned the DepthShader in Unity 5 and exported as part of your IVA model.   
* With two new variables, transparentPodDepthMaskShaderTransform and stockOverlayDepthMaskShaderTransform, you can create two seperate parent/children objects within your internal that have DepthMask shaders. See the details above for each field. With this ability you can say define a depthmask set of meshes parented by transparentPodDepthMaskShaderTransform that only have cut-outs where Windows are in your external model. This means the internal will only be visible through windows and when you toggle transparent pod mode on/off or the stock overlay mode on/off you will only ever be able to see through this depthmask meshes. If you define a set of meshes parented by stockOverlayDepthMaskShaderTransform then these meshes will be enabled/disabled when you turn the Stock Overlay feature on and off (and any meshes in transparentPodDepthMaskShaderTransform will be alternatively toggled on and off). This allows you to provide a more open-cut visible view into the Internal of the part when the user toggles the Stock Overlay feature on/off.  Make sure any model/mesh with DepthMask Shader is set to 'Kerbals' layer in unity.    

**Example ONE:**   
A Part with a Stock (wide opening) DepthShader Overlay mesh.   
![](http://i.imgur.com/FJQSsPY.png)   
This Overlay has a Parent Transform Name of: CRY-5000Internal_Stock_DM_Overlay  
This Overlay can be exported as Part of the Internal Model and no further config file is required for this Overlay to operate as a stock and transparent pod overlay.  
       
You can also export this Overlay as a Separate Mu file model. In this case it has been given the same name as the parent transform:CRY-5000Internal_Stock_DM_Overlay   
In the config file you can specify it as a second model for the internal config file:   
```
INTERNAL
{
	// Kerbal Space Program - InternalModule Config
    // The CRY-5000 Internal module. - 4 kerbal capacity with 50 units of Glykerol on-board.
	// Requires DeepFreeze mod to be installed
	// This is the standard config file of the internals (with no RasterPropMonitor installed)
	
	name = Cry-5000Internals
	MODEL
	{
		model = PlanetaryBaseInc/ModSupport/Parts/DeepFreeze/Spaces/Cry-5000Internals/Cry-5000Internals		
	}
	MODEL
	{		
		model = PlanetaryBaseInc/ModSupport/Parts/DeepFreeze/Spaces/Cry-5000Internals/CRY-5000Internal_Stock_DM_Overlay
	}
	MODULE
	{
		name = InternalSeat
		seatTransformName = Seat1
		portraitCameraName = Cam1
		allowCrewHelmet = false
	}
	MODULE
	{
		name = InternalSeat
		seatTransformName = Seat2
		portraitCameraName = Cam2
		allowCrewHelmet = false
	}
	MODULE
	{
		name = InternalSeat
		seatTransformName = Seat3
		portraitCameraName = Cam3
		allowCrewHelmet = false
	}
	MODULE
	{
		name = InternalSeat
		seatTransformName = Seat4
		portraitCameraName = Cam4
		allowCrewHelmet = false
	}	
}
```
   
I can also create a Second Mesh DepthShader overlay model like so:   
![](http://i.imgur.com/qcpu5k4.png)   
This overlay has a parent Transform name of: CRY-5000Internal_JSIATP_DM_Overlay      
I can export this as a separate model and add it as a second Overlay to the Internal ONLY if JSIAdvTransparentPods is installed by specifying a Module Manager config file:    
```
@INTERNAL[Cry-5000Internals]:FOR[PlanetarySurfaceStructures]:NEEDS[JSIAdvTransparentPods]
{	
	MODEL
	{		
		model = PlanetaryBaseInc/ModSupport/Parts/DeepFreeze/Spaces/Cry-5000Internals/CRY-5000Internal_JSIATP_DM_Overlay
	}
}
```     
   
In this way I will have my Internal model, an Overlay for Stock processing and an overlay for TransparentPods Processing.   
    
In the Part Config File where I specify the JSIAdvTransparentPods partmodule I add the parameters like this. Note in this Example a Module Manager Config file has been created to only add JSIAdvTransparentPod partmodule to my part if JSIAdvTransparentPods is installed:     
```
@PART[CRY-5000Freezer]:FOR[PlanetarySurfaceStructures]:NEEDS[JSIAdvTransparentPods]
{	
	@MODULE[DeepFreezer]	
	MODULE
	{
		name = JSIAdvTransparentPod
                transparentPodSetting = OFF
		transparentTransforms = windowLeft|windowRight
		transparentShaderName = KSP/Alpha/Translucent Specular
		transparentPodDepthMaskShaderTransform = CRY-5000Internal_JSIATP_DM_Overlay	
		stockOverlayDepthMaskShaderTransform = CRY-5000Internal_Stock_DM_Overlay
		combineDepthMaskShaders = false
	}
}
```    
     
This tells JSIAdvTransparentPods that I have two DepthMask Shader meshes and their parent transform names.   
JSIAdvTransparentPods will use the stock one when the user toggles stock overlay mode on and use the transparentpod one when the user has TransparentPods ON for that part. combineDepthMaskShaders = false tells JSIAdvTransparenPods that these two overlay meshes are stand-alone and operate separate from each other.      
   
One other alternative configuration is to create two meshes that merge together for Transparent Pod mode. This might suit some parts depending on where you want transparency in stock mode and TransparentPod Mode.   
Using our example again, We have a stock overlay with a wide cut-out (same as the first picture above) and use this for the stock overlay mode.   
For our second overlay mesh we create a second mesh that fills the gaps between the first one and what we want visible for TransparentPod Mode. For Example:   
![](http://i.imgur.com/pHkcyiA.png)   
This mesh matches the gap in the stock overlay but still leaves the windows visible/transparent.   
I export this mesh the same as before for my transparentPod mesh and add it to the Internal config file.   In this example the parent transform is called: CRY-5000Internal_JSIATP_DM_Addon_Overlay   
But this time I make one change to the Part config file changing this variable:   
**combineDepthMaskShaders = true**   
This tells JSIAdvTransparentPods to use the mesh defined in field stockOverlayDepthMaskShaderTransform when the user toggles the stock overlay feature on, and it will Combine both the stockOverlayDepthMaskShaderTransform and the transparentPodDepthMaskShaderTransform together when TransparentPod ON/AUTO mode is on for the part.    
   
**Example TWO:**   
I want a part that has transparent windows in TransparentPod mode and a stock overlay depthmask shader mesh for when the user toggles stock overlay mode. First the pics:   
Part in TransparentPod mode with TransparentPod setting ON - windows are transparent:   
![](http://i.imgur.com/xcPh6Uy.png)   
Part in TransparentPod mode with TransparentPod setting OFF - windows are opaque:   
![](http://i.imgur.com/fh7Veea.png)   
Part in Stock Overlay Mode:   
![](http://i.imgur.com/6evqv0F.png)   

How do I setup my models:   
The setup for the Part external and the Part Internal Models are the same as previous example.   
For the stock Overlay you create a mesh that has a depthshader assigned with a cut-out where you want the IVA to be visible in stock mode. Export this as a separate MU and define it in your Internal Model config file as per Example One as the stockOverlayDepthMaskShaderTransform.   
![](http://i.imgur.com/VZqkI7c.png)   
Create your second mesh with depthshader. It should cover Everything Except the Windows.   
Add a mesh for your Windows - it's normals should be pointing OUTWARDS. It can be part of your DepthMask model for transparentPodDepthMaskShaderTransform, just make sure that you assign it an appropriate shader, NOT the Depthmask shader. So in our example the mesh looks like this:   
![](http://i.imgur.com/dDlsVHG.png)     
Our Objects in Unity look like this (note the Windows object which is my Windows mesh):   
![](http://i.imgur.com/YXXAPZ8.png)   
The Windows Mesh is assigned a Specular shader (I define the config file this transform and the Transparent Shader I want JSIAdvTransparentPods to swap it to when I toggle TransparentPod setting to ON, when I toggle TransparentPod setting to OFF the default (Specular) shader I define in Unity is used.   
![](http://i.imgur.com/3NDvEEp.png)   
I then export this as a TransparentPod mu file and define it to the transparentPodDepthMaskShaderTransform field in the config file. Finally I define the transform for my Windows and the transparent shader to use on the windows.   
The first part of my InternalModel Config file:   
```
INTERNAL
{
	name = rangerInternal
	MODEL
	{
		model = Endurance/Assets/ranger_internals
		texture = ranger_IVA_1, Endurance/Assets/ranger_IVA_1
		texture = ranger_IVA_2, Endurance/Assets/ranger_IVA_2
		texture = grey_1, Endurance/Assets/grey_1
		//texture = floral_white, Endurance/Assets/floral_white
		//texture = chrome_white, Endurance/Assets/chrome_white
		texture = black_1, Endurance/Assets/black_1
		texture = orange_1, Endurance/Assets/orange_1
		//scale = 1, 1, 1
	}
	MODEL
	{
		model = Endurance/Assets/RangerIVA_stock_DM_overlay
	}
        ..... etc .....
```
By defining the stock overlay in the internal model config file it will always be there even if the user does not install JSIAdvTransparentPods.   
And I define a separate JSIAdvTransparentPods Module Manager config file to add my JSIAdvTransparentPods settings:   
```
@PART[ENrangerBody]:FOR[Endurance]:NEEDS[JSIAdvTransparentPods]
{	
	@MODULE[ENrangerBody]	
	MODULE
	{
		name = JSIAdvTransparentPod		
		transparentTransforms = Windows
		transparentShaderName = KSP/Alpha/Translucent Specular
		transparentPodDepthMaskShaderTransform = RangerIVA_transparentpod_DM_overlay
		stockOverlayDepthMaskShaderTransform = RangerIVA_stock_DM_overlay
		combineDepthMaskShaders = false
	}
}

@INTERNAL[rangerInternal]:FOR[Endurance]:NEEDS[JSIAdvTransparentPods]
{	
	MODEL
	{		
		model = Endurance/Assets/RangerIVA_transparentpod_DM_overlay
	}
}
```

  

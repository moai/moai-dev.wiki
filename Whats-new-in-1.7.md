##Changes from 1.5 to 1.7

### Lua API Changes

__MOAIAction__
* Added `MOAIAction.EVENT_START`
* Added optional `defer` parameter to `MOAIAction.attach`, `MOAIAction.addChild`, `MOAIAction.start` and a method `MOAIAction.defer()` which defers an actions update until the next time the action tree is processed
* Added `MOAIAction.getChildren()`, `MOAIAction.isPaused()`, `MOAIAction.setAutoStop` 
* Added `MOAIActionTree` class 
* Removed MOAIActionMgr

__MOAIAnimCurve__
* added `MOAIAnimCurve.getValueRange` method

__MOAIAppAndroid__
* added `MOAIAppAndroid.getSystemUptime`

__MOAIBillingAndroid__
* added `MOAIBillingAndroid.purchaseProductFortumo`


__MOAIBox2D__
* added `MOAIBox2DArbiter.getContactPoints`
* added `MOAIBox2DBody.getContactList`
* added `MOAIBox2DWeldJoint.getDampingRatio`,`MOAIBox2DWeldJoint.setDampingRatio`
* added `MOAIBox2DWeldJoint.getFrequency`,`MOAIBox2DWeldJoint.setFrequency`
* added `collideConnected` to all `MOAIBox2DWorld.add*` methods

__MOAIUtil__
* added `MOAIByteStream` which implements a stream with fixed-size internal buffer

__MOAICamera__
* added `MOAICamera.getFloorMove`, `MOAICamera.getViewVector`, `MOAICamera.lookAt`, `MOAICamera.moveFieldOfView`,`MOAICamera.seekFieldOfView`,`MOAICamera.setType`

__MOAICoroutine__
* added `MOAICoroutine.SetDefaultParent` which makes the coroutine the parent for any actions launched from this coroutine

__MOAIChipmunk__
* Removed!

__MOAIDataBuffer__
* added `MOAIDataBuffer.clear`

__MOAIDebugLines__
* added `MOAIDebugLines.COLLISION_ACTIVE_PROP_BOUNDS`, `MOAIDebugLines.COLLISION_ACTIVE_OVERLAP_PROP_BOUNDS`,`MOAIDebugLines.COLLISION_ACTIVE_TOUCHED_PROP_BOUNDS`,      `MOAIDebugLines.COLLISION_OVERLAP_PROP_BOUNDS`


__MOAIDeck__
* bit of a refactor into MOAIDeck and MOAIStandardDeck with textures and shaders being merged into a Material Batch @patrick please help here

__MOAIDraw__
* Added `MOAIDraw.drawBezierCurve`
* Added `MOAIDraw.drawElements` for rendering a vertex buffer
* Added `MOAIDraw.setBlendMode`

__MOAIGlyphCache__
* Changes around dynamic glyph cache. @patrick please help here

__MOAIEaseType__
* Ease types added:
  * `MOAIEaseType.EXTRA_SHARP_EASE_IN`
  * `MOAIEaseType.EXTRA_SHARP_EASE_OUT`
  * `MOAIEaseType.EXTRA_SHARP_SMOOTH`
  * `MOAIEaseType.EXTRA_SHARP_SMOOTH_EASE_OUT`
  * `MOAIEaseType.SOFT_SMOOTH_EASE_OUT`
  * `MOAIEaseType.SINE_EASE_IN`
  * `MOAIEaseType.SINE_EASE_OUT`
  * `MOAIEaseType.SINE_SMOOTH`
  * `MOAIEaseType.CIRC_EASE_IN`
  * `MOAIEaseType.CIRC_EASE_OUT`
  * `MOAIEaseType.CIRC_SMOOTH`
  * `MOAIEaseType.BOUNCE_IN`
  * `MOAIEaseType.BOUNCE_OUT`
  * `MOAIEaseType.BOUNCE_SMOOTH`
  * `MOAIEaseType.ELASTIC_IN`
  * `MOAIEaseType.ELASTIC_OUT`
  * `MOAIEaseType.ELASTIC_SMOOTH`
  * `MOAIEaseType.BACK_EASE_IN`
  * `MOAIEaseType.BACK_EASE_OUT`
  * `MOAIEaseType.BACK_SMOOTH`

__MOAIEnvironment__
* added `iosIFA` and `iosIFV` to `MOAIEnvironment`

__MOAIFileSystem__
* added optional `base` parameter to `getRelativePath`
* added `MOAIFileSystem.getVirtualPathInfo`
* added `MOAIFileSystem.loadFile` to quickly load entire file into string
* added `MOAIFileSystem.saveFile`
* added `MOAIFileSystem.stripPKZipTimestamps`


__MOAIFont__
* added `MOAIFont.getCache`
* added `MOAIFont.getReader`
* added `MOAIFont.setCache`
* added `MOAIFont.setFilter`
* added `MOAIFont.setShader` 

__MOAIGeometryWriter__
* New class MOAIGeometryWriter: Interface for writing and manipulating procedural geometry.

__MOAIGfxDevice__
* removed `MOAIGfxDevice.isProgrammable`
* added `MOAIGfxDevice.getMaxTextureSize`

__MOAIGfxQuadDeck2D__

* added `MOAIGfxQuadDeck2D.getQuad`, `MOAIGfxQuadDeck2D.getRect`, `MOAIGfxQuadDeck2D.getUVQuad`,`MOAIGfxQuadDeck2D.getUVRect`
* added `MOAIGfxQuadDeck2D.setMaterialID`
  
__MOAIGfxResource__
* renamed `MOAIGfxResource.softRelease` to `MOAIGfxResource.purge`
* added `MOAIGfxResource.setReloader`

__MOAIGfxState__
* REMOVED!

__MOAIGlyphCache__
* This is now the base class, see `MOAIDynamicGlyphCache` 

__MOAIGlyphCacheBase__
* REMOVED!, base is now `MOAIGlyphCache`

__MOAIProp__
* some functionality lifted to `MOAIGraphicsProp` and `MOAIGraphicsProp2D`

__MOAIHashWriter__
* added `MOAIHashWriter.setHMACKey`
* added `MOAIHashWriter.getHashBase64`
* added `MOAIHashWriter.getHashHex`
* added `MOAIHashWriter.getHash`
* added `MOAIHashWriter.getChecksum`

__MOAIHashWriterCrypto__
* like hashwriter but inside and using `moai-crypto`

__MOAIHttpTaskBase__
* added `MOAIHttpTaskBase.setSSLOptions`

__MOAIImage__
...
This discussion outlines the modifications made to the Github Coin library. These modifications were made to version 4.0.0 of the Coin library.

## Tale of Contents
* [Coin Modifications](#coin-modifications)

# **Coin Modifications**

The following modifications were made to the *coin** library:

  1. Added **[SoTransformer2Dragger.cpp](https://github.com/magic-lantern-studio/mle-documentation/wiki/SoTransformer2Dragger.cpp)** to "_src/draggers_". 
  2. Added **[SoTransformer2Dragger.h](https://github.com/magic-lantern-studio/mle-documentation/wiki/SoTransformer2Dragger.h)** to "_include/Inventor/draggers_". 
  3. Added **[Transformer2Dragger.iv](https://github.com/magic-lantern-studio/mle-documentation/wiki/Transformer2Dragger.iv)** to "_data/draggerDefaults_". 
  4. Added **[Transformer2Dragger.h](https://github.com/magic-lantern-studio/mle-documentation/wiki/Transformer2Dragger.h)** to "_build/msvc8/data/draggerDefaults_". 
  5. Declared _invalidateWorldConversionMatrices()_ method in **SoDragger.h**. 
  6. Implemented _[invalidateWorldConversionMatrices()](https://github.com/magic-lantern-studio/mle-documentation/wiki/InvalidateWorldConversionMatrices%28%29)_ method in **SoDragger.cpp**. 
  7. Added copy of **SoTransformer2Dragger.h** to **install-headers.bat** script. 
  8. Declared _setSwitchValue(SoNode *node, const int which)_ method to **SoTransformerDragger.h**. 
  9. Implemented _[setSwitchValue](https://github.com/magic-lantern-studio/mle-documentation/wiki/setSwitchValue)_ method to **SoTransformerDragger.cpp**. 
  10. Added **[SoTransformer2Manip.h](https://github.com/magic-lantern-studio/mle-documentation/wiki/SoTransformer2Manip.h)** to "_include/Inventor/manips_". 
  11. Added **[SoTransformer2Manip.cpp](https://github.com/magic-lantern-studio/mle-documentation/wiki/SoTransformer2Manip.cpp)** to "_src/manips_". 
  12. Added copy of **SoTransformer2Manip.h** to **install-headers.bat** script. 
  13. Modified _SoDragger::initClasses()_ to add _SoTransformer2Dragger::initClass()_ entry. 
  14. Modified _SoInteraction::init()_ to add _SoTransformer2Manip::initClass()_ entry. 
  15. Modified _SoDragger::getPartToLocalMatrix()_ by adding the conditional "_if (PRIVATE(this)-&gt;draggercache) {...}_". 

These modifications are now available in the *magiclantern* branch in the **coin** Github project. Refer to https://github.com/magic-lantern-studio/coin/tree/magiclantern for the source code.
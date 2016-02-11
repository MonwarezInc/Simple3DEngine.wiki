#CEntity

CEntity will get a pointer to a derivative of IResourceManager, and will ask load and release of the resource.
***
Next step: 
* Move all the SetNode* to CEntity.

***
Create a CEntityManager which will manage CEntity loading, interaction, etc...
* This will use a scenegraph for the entity.

***
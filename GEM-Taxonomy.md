
# Main Attributes
[ source: [online  glossary](https://taxonomy.openquake.org) ]


## Material of Lateral Load Resisting System [ MAT_TYPE ]
The material is that from which the Lateral Load-Resisting System is primarily constructed. If there is more than one Lateral Load-Resisting System, chose the material of the more seismically vulnerable system. Do not include materials that are non-structural or that are not part of the primary Lateral Load-resisting System. For example, if Unreinforced Masonry walls resist the majority of the lateral load in a building where most of the gravity loads are carried by say wood or steel frames, the Material Type of the Lateral Load-resisting System should be listed as Masonry, Unreinforced.

## Material Technology [ MAT_TECH ]
A more detailed description of the Material Type

## Material Properties [ MAT_PROP ]
Detailed information related to material technology, such as steel connections, types of stone masonry and mortar.

## Type of Lateral Load Resisting System [ LLRS ]
Lateral load-resisting system is the structural system that provides resistance against horizontal earthquake forces through vertical and horizontal components. It is important to identify the most appropriate lateral load-resisting system. Please refer to the descriptions of relevant glossary terms before making the selection.

## Height [HEIGHT]
The height of the building is defined in this table, measured in storeys. The number of storeys below ground is also defined, as is the height of the ground floor level above grade, and the slope of the site.

## Occupancy [OCCUPY]
The type of activity (function) that the building is used for. This does not refer directly to the number of occupants.

## Structural irregularity [] 
Structural irregularity is a feature of a building's structural arrangement, such as one storey significantly higher than other storeys, an irregular building shape or a change of structural system or material, that produces a known vulnerability during an earthquake. The user can choose a maximum of two vertical and two plan irregularities for a building. However, if a building has two irregularities of the same type (plan/vertical), the user needs to prioritize them by identifying the primary irregularity first and the secondary irregularity next.

## Floor [] 
This attribute only applies to intermediate floors above ground level that have a diaphragm action under lateral loads. The structure of ground floors is not included in this table. In the case of single storey buildings, this section should be left blank.

## Exterior walls [] 
This term is related to the material that covers most of the exterior walls of the building. If two materials each cover equal areas of walls, choose the heavier material. Where there are multiple materials present on the exterior walls, choose the material that covers more of the walls by area than any other material.
In some cases this will be the same material as "Material of the lateral load resisting system" if the lateral loads are resisted by the exterior walls and if the structural material is exposed. However in many cases the material that covers the exterior walls will be a separate cladding material that does not resist lateral loads and is laid over the lateral load-resisting structure. In both cases, the material of exterior walls should still be defined if it is known, even if it is the same material that forms the lateral load-resisting structure.

## Roof [] 
The structural system supporting the roof cladding of the building. Lean-to roofs or smaller parts of the roof that differ in structural material to the main roof are not considered.
This attribute describes the roof shape, material of the roof covering, structural system supporting the roof covering, and the roof-wall connection. For example, the roof shape may be "pitched with gable ends", roof covering could be "tile", and the roof system may be "wooden roof structure with light infill or covering".

## Building position within a block [] 
The position of a building in relation to other neighbouring buildings, in terms of the number of adjoining buildings and their location relative to the building under consideration. Adjoining is defined in this table as spaced apart a distance less than 4% of the height of the lower building.

![](https://taxonomy.openquake.org/images/buildingpositionwithinablock_diagram_-_1_400x208.jpg)

If x is less than 4% of h, the buildings are considered to be adjacent

## Shape of the building plan [] 
Shape of the building plan (often referred to as "footprint") is the shape of the projection of the exterior edge of the building at grade onto the horizontal plane. To the extent possible, it is classified according to various simple shapes and letters of the alphabet. The shape from the table that most closely resembles the shape of the building footprint should be listed. 
Where the building changes in plan cross-section (such as in the case of tower and podium, or a setback) some judgment is called for – in general, the shape that the building conforms to for the majority of its height should be listed, and may differ from the footprint (plan cross-section) at ground floor level.

## Foundation [] 
that part of the construction where the base of the building meets the ground. The foundation transmits loads from the building to the underlying soil. For example, a shallow foundation supports walls and columns in a building for hard soil conditions, and a deep foundation needs to be provided for buildings located in soft soil areas.


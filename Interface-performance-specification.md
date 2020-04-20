# Interface performance specification

## Sub system identified

1.Moving unit

2.Cleaning and storing unit

3.Casing and sensing unit
 


| **Moving Unit** |Cleaning and storing unit | Casing and sensing Unit |
|------------|-----------------------|--------------|
| **Material Interaction**| -- | -- |
| **Data Interaction** | -- | -- |
| **Spatial Interaction** | Yes | Yes|



| **Cleaning and storing unit** | Moving Unit | Casing and sensing Unit |
|------------|-----------------------|--------------|
| **Material Interaction** | -- | -- |
| **Data Interaction** | -- | -- |
| **Spatial Interaction**| Yes |Yes |



| **Casing and sensing Unit** |Cleaning and storing unit | Moving Unit|
|------------|-----------------------|--------------|
| **Material Interaction**| -- | -- |
| **Data Interaction** | Yes | Yes |
| **Spatial Interaction** | Yes | Yes |

### 1
| **Moving Unit** |Cleaning and storing unit | Casing and sensing Unit |
|------------|-----------------------|--------------|
| **Material Interaction**|         --         |                 --           |
| **Data Interaction** |                 --         |          --                |
| **Spatial Interaction** |Specification:[1] Degree of freedom is one (Rotation of cleaning brush).------ Degree of freedom is zero .Subsystem are connected to each other with no degree of freedom.  |  Specification: Degree of freedom is zero .Subsystem are connected to each other with no degree of freedom. |

### 2
| **Cleaning and storing unit** | Moving Unit | Casing and sensing Unit |
|------------|-----------------------|--------------|
| **Material Interaction** |            --        |        --         |
| **Data Interaction** |          --          |          --         |
| **Spatial Interaction**| Specification: Degree of freedom is zero .Subsystem are connected to each other with no degree of freedom. | Specification: Degree of freedom is zero .Subsystem are connected to each other with no degree of freedom.|


### 3

| **Casing and sensing Unit** |Cleaning and storing unit | Moving Unit|
|------------|-----------------------|--------------|
| **Material Interaction**| -- | -- |
| **Data Interaction** | Specification:  [1]. Sensors will detect obstacles within 20cm.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                .                                      [2]. The motor of brushes stops rotation when any obstacle detects within the 20cm | Specification: [1]. Sensors will detect obstacles within 20cm the bot will stop. [2]. Again starts when user command is given.  |
| **Spatial Interaction** | Specification : [1] Degree of freedom is one (Rotation of cleaning brush).  [2] Degree of freedom is zero .Subsystem are connected to each other with no degree of freedom. |Specification : Degree of freedom is zero .Subsystem are connected to each other with no degree of freedom. |

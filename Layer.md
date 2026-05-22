A common feature of many drawing and image editing applications is the ability to stack layers of content along a z axis toward the user’s viewpoint. Similarly, the Tablet renders each layer working from the lowest value on the z axis toward the highest. Thus, content on the higher layers may overlap content underneath.

### Identifiers
1. Name
2. Z coord
Since there is only one Tablet instance, we can don’t need to include the Tablet referential attribute in either identifier.

### Attributes

#### Name
Describes the overall purpose or reason why content should be drawn together at the same level. Examples might be “diagram”, “notes”, “header footer”, etc.

**Type**: Layer Name, based on Name

#### Z coord
This value indicates the z axis ordering with lower numbered values being drawn underneath higher valued numbers. So Level 1 is drawn first working upward. (To be user, rather than programmer friendly, our Tablet z-axis starts at 1 going upward).

**Type**: Ordinal
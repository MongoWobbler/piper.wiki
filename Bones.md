# Maya:
* Bones in Maya are called joints.
* The rigging system depends on a lot of built-in and custom attributes being set up properly on each bone.
* Running **Piper>Bones>Health Check** will check to make sure all attributes are set up properly. Note that this may not catch all cases, such as all bones requiring preferred angles. Add bone names that will often require preferred angles to **piper_config.required_preferred_angle** list to avoid incorrect validation.


## Bone Rules:  
1. The root joint must be named according to piper_config.root_joint_name and have either no parent, or be parented under a piperSkinnedMesh type node.  
**Reason**: Consistency across rigs for finding the skeleton hierarchy for export
2. Must have joints under root joint.  
**Reason**: Helpful reminder to include joints. There are edge cases in game engines where you need a mesh with a joint, in which case none of these rules would apply.
3. Joints only in skeleton hierarchy.  
**Reason**: Personal preference to keep joint hierarchy clean. Prevents having to filter out more nodes further down rig or export pipe.
4. Joints must **not** have any joint orient values other than 0, 0, 0.  
**Reason**: Piper's rigging system does not handle joint orient values Use Piper>Bones menu to help perform a lot of common functions in order to get rid of joint orient values.  
5. Segment scale compensate attribute must be turned off on **all** joints.  
**Reason**: Some game engines do not support segment scale compensate. Piper's rigging system does not support it either. Turning segment scale compensate off makes the rigs/animations more compatible with game engines.
6. Preferred angle must be set on joints that will be driven by IK. The names of these joints is found in piper_config.required_preferred_angle.  
**Reason**: Piper's rigging system uses the sign of the set preferred angle attribute to figure out which way the joint will bend.  
7. Joint must have bind length attribute.  
**Reason**: Piper's rigging system manages reference retargeting with offset controls via a second reference used as the bind pose. To save on the amount of nodes in scene, bone length is hardcoded through script and saved as a custom attribute on the joint itself.
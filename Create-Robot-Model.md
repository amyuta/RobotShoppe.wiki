Okay, this is a quick rundown of the Create Robot Model feature that we need to implement.

1. User will select 'Create' from main menu.
1. User will select 'Robot Model' from create menu. This assumes that parts have been added already.
1. The user will then need to be able to select a Head. All Heads are listed, and the user will enter the one that they want. I guess we label the heads 1 or 2 or 3 etc and the user just enters that number.
1. The user will then need to be able to select a Torso. All Torsos are listed, and the user will enter the one that they want.
1. The user will then need to be able to select a Battery. All Batteries are listed, and the user will enter the one that they want. Now, the battery count will depend on the Torso. If the Torso has 2 Battery compartments, then they need two Batteries.
1. The user will then need to be able to select a Arm. All Arms are listed, and the user will enter the one that they want. Again, we assume that they want two arms.
1. The user will then need to be able to select a Locomotor. All Locomotors are listed, and the user will enter the one that they want.
1. Finally, this model configuration is pushed onto the model vector as model #1 or whatever model number we are on. 

TO REMEMBER
When selling a model, the counts are going to come into play. For instance, if there is only 1 arm for a given model available, and someone selects that model, they must be warned that there is not enough parts in stock. Same thing with the batteries.

The mod adds a few extra materials. Here's a table. Everyone loves tables. The "links" are tooltips, which are repeated at the bottom.

Name | [War hammer stoppage](## "the IMPACT_YIELD required for a war hammer to get through armor made of this material") | [Axe stoppage](## "the IMPACT_YIELD required for an axe flat slap to get through armor made of this material") | [Blunt defense](## "the momentum required for a war hammer to get through this layer") | [War hammer offense](## "an arbitrary value that gives approximately how much damage a war hammer of this material will do") | [Spear strength](## "Relative strength for and against spears. This is purely relative, cannot be compared to axe strength.") | [Axe strength](## "Relative strength for and against axes. Again, purely relative, cannot be compared to spear.")
---|---|---|---|---|---|---
iron|196.25|392500|24000000|107|197727|199998
silver|262.25|524500|51600000|101|243181|249996
copper|223.25|446500|31080000|60|213181|219996
bronze|206.25|412500|26040000|136|237863|240998
brass|213.75|427500|41748000|68|280590|289994
steel|196.25|392500|39060000|116|302954|309996
bismuth bronze|206.25|412500|26040000|136|237863|240998
bonemold|50.0|100000|30000000|12|347727|349998
orichalcum|187.5|375000|86400000|123|390909|399995
dwemer metal|213.75|427500|83370000|170|701477|724987
elven alloy|110.5|221000|72000000|119|586363|599992
dwarven steel|196.25|392500|76356000|291|636136|647993
glass-moonstone alloy|137.5|275000|109200000|365|954545|959997
skyforge steel|196.25|392500|109200000|526|795454|799997
ebony|236.25|472500|144000000|259|1477272|1499987
daedric metal|300.0|600000|312000000|331|5909090|5999950
adamantine|5.0|10000|120000000|14|50000000|50000000
divine|25.0|50000|72000000|23|2345454|2399970

"War hammer stoppage" refers to the IMPACT_YIELD required for a war hammer to get through armor made of this material.  
"Axe stoppage" is the same, but assumes the attack is an axe strike that was stopped by the armor otherwise (happens the majority of the time).  
"Blunt defense" is a unit of force and refers to the momentum required for a war hammer to get through this layer.  
"War hammer offense" is an arbitrary value that gives approximately how much damage a war hammer of this material will do (it's arbitrary because I don't have full access to the combat code and can only approximate the effect of bending joints).  
Spear strength and axe strength are objective values; they show relative strength with the respective weapons, both defending and attacking, assuming weapons and armor of equal quality. Axes don't get through armor in general, mind. It would take a whole simulation effort to actually show what wins against what. I have code for that, but can't exactly implement it here.

And no, the axe strength things being really, really close to a "whole number" isn't a precision error or bug, that's actually how the calculations work out. It's a weighted average of SHEAR_YIELD and SHEAR_FRACTURE and the weight happens to be 40001 on SHEAR_FRACTURE.
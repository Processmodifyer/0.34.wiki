creating custom mobs are medium dificulty to program, techne cannot save minecraft classic models, programming required to do this, Use Mob Snytax to avoid crashes or other issues
# Mob
1- Create class MobName.java in com.mojang.minecraft.mob package 

2- extend Mob class, Create Public MobName(Level var1, float var2, float var3, float var4) and super(var1, var2, var3, var4)

3- Create options =

"this.heightOffset =" Height Offset of mob, Example: this.heightOffset = 0.72F; for spider

"modelName =" Model name for mob, if you put invalid model, game will crash, models:

 sheep,zombie,spider,pig,skeleton,creeper.

"textureName =" name of texture of mob in /mob folder, you can create custom texture in paint.net or photoshop.

"this.setSize(Height, Height)" size of mob, This must be Number.

"this.setPos(var2, var3, var4);" Position, keep this.

"his.deathScore =" Death Score of mob

"this.bobStrength =" bob Strength of mob

"this.ai = new AInname();" can be BasicAI or BasicAttackAI class

JumpAttackAI

4- Pepare to com.mojang.minecraft.level.MobSpawner class like


                     if(var6 == ID) {
                        var21 = new MobName(this.level, var15, var16, var17);
                     }

5- start game and check you mob
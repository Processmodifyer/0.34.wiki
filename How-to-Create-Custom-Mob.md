WORKS FOR 20191221 but NeutralAI WILL BE RESTORED LATER

creating custom mobs are medium dificulty to program, techne cannot save minecraft classic models, programming required to do this, Use Mob Snytax to avoid crashes or other issues
# Mob
### 1- Create class MobName.java in com.mojang.minecraft.mob package 

### 2- extend Mob class, Create Public MobName(Level var1, float var2, float var3, float var4) and super(var1, var2, var3, var4)

### 3- Create options =

"this.heightOffset =" Height Offset of mob, Example: this.heightOffset = 0.72F; for spider

"this.modelName =" Model name for mob, if you put invalid model, game will crash, models:

 sheep,zombie,spider,pig,skeleton,creeper.

"this.textureName =" name of texture of mob in /mob folder, you can create custom texture in paint.net or photoshop size MUST be 64x32.

"this.setSize(Height, Height)" size of mob, This must be Number or crash, snytax error, grapical glitches.

"this.setPos(var2, var3, var4);" Position, keep this.

"this.deathScore =" Death Score of mob, Can gain death score if kill them

"this.bobStrength =" bob Strength of mob, Do anything???

"this.ai = new AInname();" AI Task of mob can be BasicAI or BasicAttackAI or NeutralAI, JumpAttackAI class

### 4- Pepare to call com.mojang.minecraft.level.MobSpawner's var6 method class like


                     if(var6 == ID) {
                        var21 = new MobName(this.level, var15, var16, var17);
                     }

### 5- start game and check your mob

### Notes:

Note to this.ai: CAN BE (YOUR AI) = new (YOUR AI)(); 

Note to this.setsize: can be bigger but don't change mob's model size

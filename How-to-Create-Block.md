This version allows you create custom blocks, very easy, check out the tutorial:

# Tutorial
1- create class in eclipse rename BLOCKNAMEBlock.java. 

2- create methoid such as protected final int getTextureId(int texture) or  public final void update(Level level, int x, int y, int z, Random rand) or public final void spawnBreakParticles(Level level, int x, int y, int z, ParticleManager particleManager (Optional).

# Block.class
3- create field as public static final Block BLOCKNAME; and you need to ensure it's correct.

4- register block as 		BLOCKNAME = (new BLOCKNAMEBlock(id, textureid)).setData(Tile$SoundType.soundname,
hardness, vauleF, vauleF);
be sure to put vaules, ensure id is correct or crash.
# SessionData.class

5- create block in SessionData.java as allowedBlocks.add(Block.BLOCKNAME);
so ensure isn't used by other block or can crash game.
# Done
Check your blocks in creative mode
# Creating Custom Textures
1- use paint.net or photoshop, because paint do not save transparent, be careful, paint can blank leaves or items textures.

2- draw your custom textures, do not draw default textures.

3- click in save icon in paint.net and in photoshop click file/save.

4- got to you IDE, put texture id in you block.

and done. your block have custom textures!

WARNING:IF YOU PUT TEXTURE ID 0000 or BELOW WILL CRASH GAME, AVOID THIS.

1:IF YOU PUT PublicVoid(Texture:1) SNYTAX ERROR WILL BE SHOWN IN COMPILER. please learn java to do this if you are non-
programmer
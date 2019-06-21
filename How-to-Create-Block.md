1- create class in eclipse rename BLOCKNAMEBlock.java. 

# Tutorial

2- create methoid such as protected final int getTextureId(int texture) or  public final void update(Level level, int x, int y, int z, Random rand) or public final void spawnBreakParticles(Level level, int x, int y, int z, ParticleManager particleManager (Optional).

# Block.class
3- create field as public static final Block BLOCKNAME; and you need to ensure it's correct.

4- register block as 		BLOCKNAME = (new BLOCKNAMEBlock(id, textureid)).setData(Tile$SoundType.soundname,
hardness, vauleF, vauleF);
be sure to put vaules, ensure id is correct.
# SessionData.class

5- create block in SessionData.java as allowedBlocks.add(Block.BLOCKNAME);
so ensure isn't used by other block or can crash game.
# Done
TEST

 
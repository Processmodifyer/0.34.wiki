1- create class in eclipse rename BLOCKNAMEBlock.java

# Tutorial

2- create methoid such as protected final int getTextureId(int texture) or  public final void update(Level level, int x, int y, int z, Random rand) or public final void spawnBreakParticles(Level level, int x, int y, int z, ParticleManager particleManager (Optional)

# Block.class
3- create field as public static final Block BLOCKNAME;

4- register block as 		BLOCKNAME = (new BLOCKNAMEBlock(vaule, vaule)).setData(Tile$SoundType.soundname,
vauleF, vauleF, vauleF);

# SessionData.class

5- create block in SessionData.java as allowedBlocks.add(Block.BLOCKNAME);

# Done
TEST

 
1- create class in eclipse rename <BLOCKNAME>Block.java
2- create methoid such as protected final int getTextureId(int texture) or  public final void update(Level level, int x, int y, int z, Random rand) or public final void spawnBreakParticles(Level level, int x, int y, int z, ParticleManager particleManager (Optional)
3- Save
4- create field as public static final Block <BLOCKNAME>;
5- register block as 		<BLOCKNAME> = (new <BLOCKNAME>Block(18, 22)).setData(Tile$SoundType.grass, 1.0F, 0.4F, 0.2F);
6- create block in SessionData.java as allowedBlocks.add(Block.<BLOCKNAME>);
TEST

 
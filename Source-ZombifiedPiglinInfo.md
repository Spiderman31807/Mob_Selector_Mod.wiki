```
package playasmob;

import net.minecraft.world.phys.AABB;
import net.minecraft.world.level.levelgen.structure.Structure;
import net.minecraft.world.level.levelgen.structure.BuiltinStructures;
import net.minecraft.world.level.biome.Biomes;
import net.minecraft.world.level.biome.Biome;
import net.minecraft.world.level.Level;
import net.minecraft.world.item.Items;
import net.minecraft.world.item.ItemStack;
import net.minecraft.world.entity.player.Player;
import net.minecraft.world.entity.monster.ZombifiedPiglin;
import net.minecraft.world.entity.monster.Zombie;
import net.minecraft.world.entity.ai.attributes.Attributes;
import net.minecraft.world.entity.Pose;
import net.minecraft.world.entity.NeutralMob;
import net.minecraft.world.entity.LivingEntity;
import net.minecraft.world.entity.EntityType;
import net.minecraft.world.entity.EntitySelector;
import net.minecraft.world.entity.EntityDimensions;
import net.minecraft.world.damagesource.DamageSource;
import net.minecraft.util.valueproviders.UniformInt;
import net.minecraft.util.TimeUtil;
import net.minecraft.sounds.SoundEvents;
import net.minecraft.sounds.SoundEvent;
import net.minecraft.server.level.ServerLevel;
import net.minecraft.resources.ResourceKey;
import net.minecraft.nbt.CompoundTag;
import net.minecraft.client.renderer.entity.state.ZombifiedPiglinRenderState;
import net.minecraft.client.renderer.entity.state.EntityRenderState;
import net.minecraft.client.renderer.entity.ZombifiedPiglinRenderer;
import net.minecraft.client.renderer.entity.EntityRenderer;
import net.minecraft.client.model.geom.ModelLayers;

import java.util.UUID;
import java.util.List;

public class ZombifiedPiglinInfo extends CurableZombieInfo implements NeutralMob {
	public static final EntityDimensions BabyHitbox = EntityType.ZOMBIFIED_PIGLIN.getDimensions().scale(0.5F).withEyeHeight(0.97F);
	public static final UniformInt FirstAngerSoundDelay = TimeUtil.rangeOfSeconds(0, 1);
	public static final UniformInt AlertInterval = TimeUtil.rangeOfSeconds(4, 6);
	public static final UniformInt AngerTime = TimeUtil.rangeOfSeconds(20, 39);
	public int playFirstAngerSoundIn;
	public int remainingPersistentAngerTime;
	public UUID persistentAngerTarget;
	public int ticksUntilNextAlert;

	public ZombifiedPiglinInfo(Player player, CompoundTag compound) {
		super(EntityType.ZOMBIFIED_PIGLIN, ZombifiedPiglin.class, player, compound);
	}

	public ZombifiedPiglinInfo(Player player) {
		this(player, null);
	}

	public ZombifiedPiglinInfo() {
		this(null);
	}

	@Override
	public boolean canAttack(LivingEntity target) {
		return super.canAttack(target);
	}

	@Override
	public void setLastHurtByPlayer(Player player) {
		super.setLastHurtByPlayer(player);
	}

	@Override
	public void setLastHurtByMob(LivingEntity entity) {
		super.setLastHurtByMob(entity);
	}

	@Override
	public LivingEntity getLastHurtByMob() {
		return super.getLastHurtByMob();
	}

	@Override
	public ResourceKey<Level> getRespawnDimension() {
		return this.random.nextBoolean() ? Level.NETHER : Level.OVERWORLD;
	}

	@Override
	public List<ResourceKey<Biome>> getRespawnBiomes(ResourceKey<Level> dimension) {
		return dimension.equals(Level.NETHER) ? List.of(Biomes.NETHER_WASTES) : super.getRespawnBiomes(dimension);
	}

	@Override
	public List<ResourceKey<Structure>> getRespawnStructures(ResourceKey<Level> dimension) {
		return dimension.equals(Level.OVERWORLD)
				? List.of(BuiltinStructures.RUINED_PORTAL_DESERT, BuiltinStructures.RUINED_PORTAL_JUNGLE, BuiltinStructures.RUINED_PORTAL_MOUNTAIN, BuiltinStructures.RUINED_PORTAL_OCEAN, BuiltinStructures.RUINED_PORTAL_STANDARD,
						BuiltinStructures.RUINED_PORTAL_SWAMP)
				: super.getRespawnStructures(dimension);
	}

	// Custom Code
	@Override
	public EntityRenderer getRenderer() {
		return new ZombifiedPiglinRenderer(Utils.getContext(), ModelLayers.ZOMBIFIED_PIGLIN, ModelLayers.ZOMBIFIED_PIGLIN_BABY, ModelLayers.ZOMBIFIED_PIGLIN_INNER_ARMOR, ModelLayers.ZOMBIFIED_PIGLIN_OUTER_ARMOR,
				ModelLayers.ZOMBIFIED_PIGLIN_BABY_INNER_ARMOR, ModelLayers.ZOMBIFIED_PIGLIN_BABY_OUTER_ARMOR);
	}

	@Override
	public EntityRenderState createState() {
		return new ZombifiedPiglinRenderState();
	}

	@Override
	public void modifyState(EntityRenderState state) {
		super.modifyState(state);
		if (state instanceof ZombifiedPiglinRenderState zombieState)
			zombieState.isAggressive = this.isAggressive();
	}

	@Override
	public void finishConversion(ServerLevel server) {
		this.changeInfo(EntityType.PIGLIN, true);
	}

	@Override
	public float getSpeed(float original) {
		float speed = super.getSpeed(original);
		return !this.isBaby() && this.isAngry() ? speed + 0.05f : speed;
	}

	// ZombeifiedPiglin.class Code
	@Override
	public void setPersistentAngerTarget(UUID uuid) {
		this.persistentAngerTarget = uuid;
	}

	@Override
	public EntityDimensions getDimensions(Pose pose) {
		return this.isBaby() ? this.dynamicHitbox(BabyHitbox, pose) : super.getDimensions(pose);
	}

	@Override
	public boolean convertsInWater() {
		return false;
	}

	@Override
	public boolean serverAiStep(Object object) {
		if (this.level() instanceof ServerLevel server)
			this.updatePersistentAnger(server, true);
		if (this.getTarget() != null)
			this.maybeAlertOthers();
		return super.serverAiStep(null);
	}

	public void maybePlayFirstAngerSound() {
		if (this.playFirstAngerSoundIn > 0) {
			this.playFirstAngerSoundIn--;
			if (this.playFirstAngerSoundIn == 0)
				this.playAngerSound();
		}
	}

	public void maybeAlertOthers() {
		if (this.ticksUntilNextAlert > 0) {
			this.ticksUntilNextAlert--;
		} else {
			if (this.hasLineOfSight(this.getTarget()))
				this.alertOthers();
			this.ticksUntilNextAlert = AlertInterval.sample(this.random);
		}
	}

	public void alertOthers() {
		double d0 = 16;
		AABB aabb = AABB.unitCubeFromLowerCorner(this.position()).inflate(d0, 10.0, d0);
		this.level().getEntitiesOfClass(ZombifiedPiglin.class, aabb, EntitySelector.NO_SPECTATORS).stream().filter(piglin -> piglin.getTarget() == null).filter(piglin -> !piglin.isAlliedTo(this.getTarget()))
				.forEach(piglin -> piglin.setTarget(this.getTarget()));
	}

	public void playAngerSound() {
		this.playSound(SoundEvents.ZOMBIFIED_PIGLIN_ANGRY, this.getSoundVolume(1) * 2, this.getVoicePitch() * 1.8f);
	}

	@Override
	public void setTarget(LivingEntity target) {
		if (this.getTarget() == null && target != null) {
			this.playFirstAngerSoundIn = FirstAngerSoundDelay.sample(this.random);
			this.ticksUntilNextAlert = AlertInterval.sample(this.random);
		}
		if (target instanceof Player player)
			this.setLastHurtByPlayer(player);
		super.setTarget(target);
	}

	@Override
	public void startPersistentAngerTimer() {
		this.setRemainingPersistentAngerTime(AngerTime.sample(this.random));
	}

	@Override
	public CompoundTag saveData() {
		CompoundTag compound = super.saveData();
		this.addPersistentAngerSaveData(compound);
		return compound;
	}

	@Override
	public void loadData(CompoundTag compound) {
		super.loadData(compound);
		this.readPersistentAngerSaveData(this.level(), compound);
	}

	@Override
	public void setRemainingPersistentAngerTime(int time) {
		this.remainingPersistentAngerTime = time;
	}

	@Override
	public int getRemainingPersistentAngerTime() {
		return this.remainingPersistentAngerTime;
	}

	@Override
	public SoundEvent getAmbientSound() {
		return this.isAngry() ? SoundEvents.ZOMBIFIED_PIGLIN_ANGRY : SoundEvents.ZOMBIFIED_PIGLIN_AMBIENT;
	}

	@Override
	public SoundEvent getHurtSound(SoundEvent original, DamageSource source) {
		return SoundEvents.ZOMBIFIED_PIGLIN_HURT;
	}

	@Override
	public SoundEvent getDeathSound(SoundEvent original) {
		return SoundEvents.ZOMBIFIED_PIGLIN_DEATH;
	}

	@Override
	public ItemStack spawnedMainHandStack() {
		return new ItemStack(Items.GOLDEN_SWORD);
	}

	@Override
	public ItemStack getSkull() {
		return ItemStack.EMPTY;
	}

	@Override
	public void randomizeReinforcementsChance() {
		this.getAttribute(Attributes.SPAWN_REINFORCEMENTS_CHANCE).setBaseValue(0.0);
	}

	@Override
	public UUID getPersistentAngerTarget() {
		return this.persistentAngerTarget;
	}
}
```
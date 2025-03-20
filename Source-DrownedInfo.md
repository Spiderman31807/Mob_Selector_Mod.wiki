```
package playasmob;

import net.minecraft.world.phys.Vec3;
import net.minecraft.world.level.material.Fluids;
import net.minecraft.world.level.biome.Biomes;
import net.minecraft.world.level.biome.Biome;
import net.minecraft.world.level.Level;
import net.minecraft.world.item.Items;
import net.minecraft.world.item.ItemStack;
import net.minecraft.world.entity.player.Player;
import net.minecraft.world.entity.monster.Zombie;
import net.minecraft.world.entity.Pose;
import net.minecraft.world.entity.MoverType;
import net.minecraft.world.entity.EntityType;
import net.minecraft.world.entity.EntityDimensions;
import net.minecraft.world.damagesource.DamageSource;
import net.minecraft.sounds.SoundEvents;
import net.minecraft.sounds.SoundEvent;
import net.minecraft.resources.ResourceKey;
import net.minecraft.nbt.CompoundTag;
import net.minecraft.client.renderer.entity.EntityRenderer;
import net.minecraft.client.renderer.entity.DrownedRenderer;

import java.util.List;

public class DrownedInfo extends ZombieInfo {
	public DrownedInfo(Player player, CompoundTag compound) {
		super(player, compound);
	}

	public DrownedInfo(Player player) {
		this(player, null);
	}

	public DrownedInfo() {
		this(null);
	}

	// Custom Code
	@Override
	public EntityRenderer getRenderer() {
		return new DrownedRenderer(Utils.getContext());
	}

	@Override
	public EntityType<? extends Zombie> getType(EntityType original) {
		return EntityType.DROWNED;
	}

	@Override
	public EntityDimensions dynamicHitbox(EntityDimensions hitbox, Pose pose) {
		if (pose.equals(Pose.SWIMMING))
			return hitbox.scale(this.getAgeScale());
		return super.dynamicHitbox(hitbox, pose);
	}

	@Override
	public float swimAngle() {
		return 0f;
	}

	@Override
	public List<ResourceKey<Biome>> getRespawnBiomes(ResourceKey<Level> dimension) {
		return dimension == Level.OVERWORLD ? List.of(Biomes.RIVER, Biomes.OCEAN, Biomes.WARM_OCEAN, Biomes.LUKEWARM_OCEAN, Biomes.COLD_OCEAN, Biomes.DEEP_OCEAN, Biomes.DEEP_COLD_OCEAN, Biomes.DEEP_LUKEWARM_OCEAN) : List.of();
	}

	@Override
	public RespawnUtils.HeightType getRespawnHeight(ResourceKey<Level> dimension) {
		return dimension == Level.OVERWORLD ? new RespawnUtils.HeightType(false, List.of(Fluids.WATER, Fluids.FLOWING_WATER), this.level().isDay(), true, List.of(Fluids.WATER, Fluids.FLOWING_WATER), true) : super.getRespawnHeight(dimension);
	}

	// Drowned.class Code
	@Override
	public SoundEvent getAmbientSound() {
		return this.isInWater() ? SoundEvents.DROWNED_AMBIENT_WATER : SoundEvents.DROWNED_AMBIENT;
	}

	@Override
	public SoundEvent getHurtSound(SoundEvent original, DamageSource source) {
		return this.isInWater() ? SoundEvents.DROWNED_HURT_WATER : SoundEvents.DROWNED_HURT;
	}

	@Override
	public SoundEvent getDeathSound(SoundEvent original) {
		return this.isInWater() ? SoundEvents.DROWNED_DEATH_WATER : SoundEvents.DROWNED_DEATH;
	}

	@Override
	public SoundEvent getStepSound() {
		return SoundEvents.DROWNED_STEP;
	}

	@Override
	public SoundEvent getSwimSound(SoundEvent original) {
		return SoundEvents.DROWNED_SWIM;
	}

	@Override
	public boolean canSpawnInLiquids() {
		return true;
	}

	@Override
	public ItemStack getSkull() {
		return ItemStack.EMPTY;
	}

	@Override
	public ItemStack spawnedMainHandStack() {
		if ((double) this.random.nextFloat() > 0.9) {
			int i = this.random.nextInt(16);
			if (i < 10)
				return new ItemStack(Items.TRIDENT);
			return new ItemStack(Items.FISHING_ROD);
		}
		return super.spawnedMainHandStack();
	}

	@Override
	public boolean convertsInWater() {
		return false;
	}

	@Override
	public boolean isPushedByFluid(boolean original) {
		return super.isPushedByFluid(original) && !this.isSwimming();
	}

	@Override
	public boolean travel(Object object, Vec3 movement) {
		if (this.isControlledByLocalInstance() && this.isSwimming()) {
			this.moveRelative(0.01F, movement);
			this.move(MoverType.SELF, this.getDeltaMovement());
			this.setDeltaMovement(this.getDeltaMovement().scale(0.9));
			return false;
		}
		return super.travel(null, movement);
	}
}
```
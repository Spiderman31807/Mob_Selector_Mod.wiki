```
package playasmob;

import net.minecraft.world.level.biome.Biomes;
import net.minecraft.world.level.biome.Biome;
import net.minecraft.world.level.Level;
import net.minecraft.world.item.ItemStack;
import net.minecraft.world.entity.player.Player;
import net.minecraft.world.entity.monster.Zombie;
import net.minecraft.world.entity.LivingEntity;
import net.minecraft.world.entity.EntityType;
import net.minecraft.world.entity.Entity;
import net.minecraft.world.effect.MobEffects;
import net.minecraft.world.effect.MobEffectInstance;
import net.minecraft.world.damagesource.DamageSource;
import net.minecraft.sounds.SoundEvents;
import net.minecraft.sounds.SoundEvent;
import net.minecraft.server.level.ServerLevel;
import net.minecraft.resources.ResourceKey;
import net.minecraft.nbt.CompoundTag;
import net.minecraft.client.renderer.entity.HuskRenderer;
import net.minecraft.client.renderer.entity.EntityRenderer;

import java.util.List;

public class HuskInfo extends ZombieInfo {
	public HuskInfo(Player player, CompoundTag compound) {
		super(player, compound);
	}

	public HuskInfo(Player player) {
		this(player, null);
	}

	public HuskInfo() {
		this(null);
	}

	// Custom Code
	@Override
	public EntityRenderer getRenderer() {
		return new HuskRenderer(Utils.getContext());
	}

	@Override
	public EntityType<? extends Zombie> getType(EntityType original) {
		return EntityType.HUSK;
	}

	@Override
	public List<ResourceKey<Biome>> getRespawnBiomes(ResourceKey<Level> dimension) {
		return dimension == Level.OVERWORLD ? List.of(Biomes.DESERT) : List.of();
	}

	// Husk.class Code
	@Override
	public boolean isSunSensitive() {
		return false;
	}

	@Override
	public SoundEvent getAmbientSound() {
		return SoundEvents.HUSK_AMBIENT;
	}

	@Override
	public SoundEvent getHurtSound(SoundEvent original, DamageSource source) {
		return SoundEvents.HUSK_HURT;
	}

	@Override
	public SoundEvent getDeathSound(SoundEvent original) {
		return SoundEvents.HUSK_DEATH;
	}

	@Override
	public SoundEvent getStepSound() {
		return SoundEvents.HUSK_STEP;
	}

	@Override
	public boolean doHurtTarget(boolean original, ServerLevel server, Entity victim) {
		if (!super.doHurtTarget(original, server, victim))
			return false;
		if (this.getMainHandItem().isEmpty() && victim instanceof LivingEntity target) {
			float duration = this.level().getCurrentDifficultyAt(this.blockPosition()).getEffectiveDifficulty();
			target.addEffect(new MobEffectInstance(MobEffects.HUNGER, 140 * (int) duration), this.player);
		}
		return true;
	}

	@Override
	public void doUnderWaterConversion() {
		this.convertToZombieType(EntityType.ZOMBIE);
		if (!this.isSilent())
			this.level().levelEvent(null, 1041, this.blockPosition(), 0);
	}

	@Override
	public ItemStack getSkull() {
		return ItemStack.EMPTY;
	}
}
```
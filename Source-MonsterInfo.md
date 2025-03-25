```
package playasmob;

import net.minecraft.world.level.Level;
import net.minecraft.world.entity.player.Player;
import net.minecraft.world.entity.monster.Enemy;
import net.minecraft.world.entity.LivingEntity;
import net.minecraft.world.entity.EntityType;
import net.minecraft.world.damagesource.DamageSource;
import net.minecraft.sounds.SoundSource;
import net.minecraft.sounds.SoundEvents;
import net.minecraft.sounds.SoundEvent;
import net.minecraft.resources.ResourceKey;
import net.minecraft.nbt.CompoundTag;

public abstract class MonsterInfo extends MobInfo implements Enemy {
	public MonsterInfo(EntityType type, Class typeClass, Player player, CompoundTag compound) {
		super(type, typeClass, player, compound);
	}

	// Custom Code
	@Override
	public RespawnUtils.HeightType getRespawnHeight(ResourceKey<Level> dimension) {
		return dimension == Level.OVERWORLD && this.level().isDay() ? RespawnUtils.HeightType.Underground : super.getRespawnHeight(dimension);
	}

	// Monster.class Code
	@Override
	public SoundSource getSoundSource(SoundSource original) {
		return SoundSource.HOSTILE;
	}

	@Override
	public SoundEvent getSwimSound(SoundEvent original) {
		return SoundEvents.HOSTILE_SWIM;
	}

	@Override
	public SoundEvent getSwimSplashSound(SoundEvent original) {
		return SoundEvents.HOSTILE_SPLASH;
	}

	@Override
	public SoundEvent getHurtSound(SoundEvent original, DamageSource source) {
		return SoundEvents.HOSTILE_HURT;
	}

	@Override
	public SoundEvent getDeathSound(SoundEvent original) {
		return SoundEvents.HOSTILE_DEATH;
	}

	@Override
	public LivingEntity.Fallsounds getFallSounds(LivingEntity.Fallsounds original) {
		return new LivingEntity.Fallsounds(SoundEvents.HOSTILE_SMALL_FALL, SoundEvents.HOSTILE_BIG_FALL);
	}
}
```
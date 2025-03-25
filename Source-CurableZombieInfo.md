```
package playasmob;

import net.minecraft.world.level.block.state.BlockState;
import net.minecraft.world.level.block.Blocks;
import net.minecraft.world.level.block.BedBlock;
import net.minecraft.world.item.component.Consumable;
import net.minecraft.world.item.Items;
import net.minecraft.world.item.ItemStack;
import net.minecraft.world.food.FoodProperties;
import net.minecraft.world.entity.player.Player;
import net.minecraft.world.entity.EntityType;
import net.minecraft.world.effect.MobEffects;
import net.minecraft.world.effect.MobEffectInstance;
import net.minecraft.sounds.SoundEvents;
import net.minecraft.server.level.ServerLevel;
import net.minecraft.nbt.CompoundTag;
import net.minecraft.core.BlockPos;

import java.util.UUID;

public abstract class CurableZombieInfo extends ZombieInfo {
	public static final Synched converting = Synched.Converting;
	public int conversionTime;
	public UUID conversionStarter;

	public CurableZombieInfo(EntityType type, Class typeClass, Player player, CompoundTag compound) {
		super(type, typeClass, player, compound);
	}
	
	@Override
	public void reset() {
		super.reset();
		this.reset(converting);
		this.conversionTime = 0;
		this.conversionStarter = null;
	}

	@Override
	public void ate(ItemStack stack, Consumable consumer, FoodProperties foodInfo) {
		super.ate(stack, consumer, foodInfo);
		if (!this.level().isClientSide && !this.isConverting() && stack.is(Items.GOLDEN_APPLE) && this.hasEffect(MobEffects.WEAKNESS))
			this.startConverting(this.getUUID(), this.random.nextInt(2401) + 3600);
	}

	@Override
	public CompoundTag saveData() {
		CompoundTag compound = super.saveData();
		compound.putInt("ConversionTime", this.isConverting() ? this.conversionTime : -1);
		if (this.conversionStarter != null)
			compound.putUUID("ConversionPlayer", this.conversionStarter);
		return compound;
	}

	@Override
	public void loadData(CompoundTag compound) {
		super.loadData(compound);
		if (compound.contains("ConversionTime", 99) && compound.getInt("ConversionTime") > -1)
			this.startConverting(compound.hasUUID("ConversionPlayer") ? compound.getUUID("ConversionPlayer") : null, compound.getInt("ConversionTime"));
	}

	@Override
	public boolean serverAiStep(Object object) {
		if (this.level() instanceof ServerLevel server && this.isAlive() && this.isConverting()) {
			this.conversionTime -= this.getConversionProgress();
			if (this.conversionTime <= 0)
				this.finishConversion(server);
		}
		return super.serverAiStep(null);
	}

	public boolean isConverting() {
		return this.get(converting);
	}

	public void startConverting(UUID uuid, int time) {
		this.conversionStarter = uuid;
		this.conversionTime = time;
		this.set(converting, true);
		this.removeEffect(MobEffects.WEAKNESS);
		this.addEffect(new MobEffectInstance(MobEffects.DAMAGE_BOOST, time, Math.min(this.level().getDifficulty().getId() - 1, 0)));
		this.level().broadcastEntityEvent(this.player, (byte) 16);
	}

	@Override
	public boolean handleEntityEvent(Object object, byte event) {
		if (event == 16) {
			if (!this.isSilent())
				this.level().playLocalSound(this.getX(), this.getEyeY(), this.getZ(), SoundEvents.ZOMBIE_VILLAGER_CURE, this.getSoundSource(), 1.0F + this.random.nextFloat(), this.random.nextFloat() * 0.7F + 0.3F, false);
		}
		return super.handleEntityEvent(null, event);
	}

	abstract void finishConversion(ServerLevel server);

	public void setConversionTime(int time) {
		this.conversionTime = time;
	}

	public int getConversionProgress() {
		int progress = 1;
		if (this.random.nextFloat() < 0.01F) {
			int bonus = 0;
			BlockPos.MutableBlockPos blockpos$mutableblockpos = new BlockPos.MutableBlockPos();
			for (int xOffset = (int) this.getX() - 4; xOffset < (int) this.getX() + 4 && bonus < 14; xOffset++) {
				for (int yOffset = (int) this.getY() - 4; yOffset < (int) this.getY() + 4 && bonus < 14; yOffset++) {
					for (int zOffset = (int) this.getZ() - 4; zOffset < (int) this.getZ() + 4 && bonus < 14; zOffset++) {
						BlockState blockstate = this.level().getBlockState(blockpos$mutableblockpos.set(xOffset, yOffset, zOffset));
						if (blockstate.is(Blocks.IRON_BARS) || blockstate.getBlock() instanceof BedBlock) {
							if (this.random.nextFloat() < 0.3F)
								progress++;
							bonus++;
						}
					}
				}
			}
		}
		return progress;
	}
}
```
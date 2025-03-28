```
package playasmob;

import net.minecraft.world.phys.Vec3;
import net.minecraft.world.level.levelgen.structure.Structure;
import net.minecraft.world.level.levelgen.structure.BuiltinStructures;
import net.minecraft.world.level.block.state.BlockState;
import net.minecraft.world.level.block.LavaCauldronBlock;
import net.minecraft.world.level.block.CampfireBlock;
import net.minecraft.world.level.block.Blocks;
import net.minecraft.world.level.block.Block;
import net.minecraft.world.level.block.BaseFireBlock;
import net.minecraft.world.level.Level;
import net.minecraft.world.item.crafting.RecipeType;
import net.minecraft.world.item.component.Consumables;
import net.minecraft.world.item.component.Consumable;
import net.minecraft.world.item.Items;
import net.minecraft.world.item.ItemUseAnimation;
import net.minecraft.world.item.ItemStack;
import net.minecraft.world.food.Foods;
import net.minecraft.world.food.FoodProperties;
import net.minecraft.world.food.FoodData;
import net.minecraft.world.entity.projectile.SmallFireball;
import net.minecraft.world.entity.player.Player;
import net.minecraft.world.entity.monster.Blaze;
import net.minecraft.world.entity.EntityType;
import net.minecraft.world.damagesource.DamageSource;
import net.minecraft.tags.BlockTags;
import net.minecraft.sounds.SoundEvents;
import net.minecraft.sounds.SoundEvent;
import net.minecraft.resources.ResourceKey;
import net.minecraft.nbt.CompoundTag;
import net.minecraft.core.particles.ParticleTypes;
import net.minecraft.core.BlockPos;
import net.minecraft.client.renderer.entity.EntityRenderer;
import net.minecraft.client.renderer.entity.BlazeRenderer;
import net.minecraft.client.Minecraft;
import net.minecraft.client.KeyMapping;

import java.util.List;

public class BlazeInfo extends MonsterInfo implements SmelterInfo {
	public static final Synched charge = Synched.Charge;
	public static final Synched cooldown = Synched.AttackCooldown;
	public static final Synched phase = Synched.AttackPhase;
	public float allowedHeightOffset = 0.5f;
	public int nextHeightOffsetChangeTick;
	public int foodFireTick;

	public BlazeInfo(Player player, CompoundTag compound) {
		super(EntityType.BLAZE, Blaze.class, player, compound);
	}

	public BlazeInfo(Player player) {
		this(player, null);
	}

	public BlazeInfo() {
		this(null);
	}

	// Custom Code
	@Override
	public void reset() {
		super.reset();
		this.reset(charge);
		this.reset(cooldown);
		this.reset(phase);
		this.allowedHeightOffset = 0.5f;
		this.nextHeightOffsetChangeTick = 0;
		this.foodFireTick = 0;
	}

	@Override
	public EntityRenderer getRenderer() {
		return new BlazeRenderer(Utils.getContext());
	}

	@Override
	public Diet getDiet() {
		Diet diet = new Diet();
		diet.addFood(Items.BLAZE_POWDER, true, Foods.COOKIE);
		diet.addFood(Items.BLAZE_ROD, true, Foods.APPLE);
		diet.addFood(Items.GUNPOWDER, true, Foods.DRIED_KELP);
		diet.addFood(Items.COAL, true, Foods.BREAD);
		diet.addFood(Items.CHARCOAL, true, Foods.BREAD);
		diet.addFood(Items.LAVA_BUCKET, FoodFactory.createConsumeData(ItemUseAnimation.DRINK, false), FoodFactory.createFoodData(8, 1.2f));
		return diet;
	}

	@Override
	public void ate(ItemStack stack, Consumable consumeData, FoodProperties foodData) {
		super.ate(stack, consumeData, foodData);
		if (stack.getBurnTime(RecipeType.SMELTING, this.level().fuelValues()) > 0)
			this.getCooldowns().addCooldown(stack, 20);
	}

	@Override
	public FoodProperties getFoodData(ItemStack stack) {
		if (super.getFoodData(stack) instanceof FoodProperties data)
			return data;
		int fuel = stack.getBurnTime(RecipeType.SMELTING, this.level().fuelValues());
		if (fuel == 0)
			return null;
		float sat = Math.clamp(0.4f * (fuel / 1600), 0.1f, 1.2f);
		return FoodFactory.createFoodData(1, sat);
	}

	@Override
	public Consumable getConsumeData(ItemStack stack) {
		if (super.getConsumeData(stack) instanceof Consumable data)
			return data;
		int fuel = stack.getBurnTime(RecipeType.SMELTING, this.level().fuelValues());
		if (fuel > 0)
			return Consumables.DEFAULT_FOOD;
		return null;
	}

	@Override
	public boolean canEat(ItemStack stack) {
		if (super.canEat(stack))
			return true;
		return stack.getBurnTime(RecipeType.SMELTING, this.level().fuelValues()) > 0;
	}

	@Override
	public ResourceKey<Level> getRespawnDimension() {
		return Level.NETHER;
	}

	@Override
	public List<ResourceKey<Structure>> getRespawnStructures(ResourceKey<Level> dimension) {
		return dimension.equals(Level.NETHER) ? List.of(BuiltinStructures.FORTRESS) : super.getRespawnStructures(dimension);
	}

	@Override
	public void press(int key, boolean pressed, int time) {
		if (key == 1 && pressed && this.<Integer>get(cooldown) == 0 && this.<Integer>get(phase) == 0)
			this.startFlameAttack();
		if (key == 2 && pressed)
			this.trySmelting();
	}

	@Override
	public List<HudIcon> getIcons(float partialTick) {
		if(this.isSpectator())
			return super.getIcons(partialTick);
		HudIcon attack = new HudIcon("textures/item/blaze_powder.png");
		if (this.<Integer>get(phase) < 2 && this.<Integer>get(this.cooldown) > 0)
			attack.countdown(this.<Integer>get(this.cooldown) / 20 + 1);
		attack.useable(this.<Integer>get(phase) == 0 && attack.countdown == 0);
		if (attack.useable)
			attack.key(Keybinds.Key1);
		KeyMapping jumpKey = Utils.clientSettings().keyJump;
		HudIcon levitate = new HudIcon("textures/mob_effect/" + (jumpKey.isDown() ? "levitation" : "slow_falling") + ".png").key(jumpKey).using(jumpKey.isDown()).useable(this.isAlive());
		return List.of(attack, levitate.offsetX(attack, true), this.smeltIcon(Keybinds.Key2).offsetX(levitate, true));
	}

	@Override
	public boolean playStepSound(Object object, BlockPos pos, BlockState state) {
		return false;
	}

	public boolean eatFireBlock() {
		if (!this.eatFlameState(this.getOnPos()))
			return this.eatFlameState(this.blockPosition());
		return true;
	}

	public boolean eatFlameState(BlockPos pos) {
		BlockState state = this.level().getBlockState(pos);
		Block block = state.getBlock();
		if (block instanceof BaseFireBlock fire)
			return this.level().removeBlock(pos, false);
		if (block instanceof LavaCauldronBlock cauldron)
			return this.level().setBlockAndUpdate(pos, Blocks.CAULDRON.defaultBlockState());
		if (block instanceof CampfireBlock campfire) {
			campfire.dowse(this.player, this.level(), pos, state);
			return true;
		}
		return false;
	}

	public void startFlameAttack() {
		if(!this.isSpectator()) {
			this.setCharged(true);
			this.set(cooldown, 60);
			this.set(phase, 1);
		}
	}

	// Blaze.class Code
	@Override
	public SoundEvent getAmbientSound() {
		return SoundEvents.BLAZE_AMBIENT;
	}

	@Override
	public SoundEvent getHurtSound(SoundEvent original, DamageSource source) {
		return SoundEvents.BLAZE_HURT;
	}

	@Override
	public SoundEvent getDeathSound(SoundEvent original) {
		return SoundEvents.BLAZE_DEATH;
	}

	@Override
	public float getLightLevelDependentMagicValue(float original) {
		return 1;
	}

	@Override
	public boolean aiStep(Object object) {
		if (!this.onGround() && this.getDeltaMovement().y < 0.0)
			this.setDeltaMovement(this.getDeltaMovement().multiply(1.0, 0.6, 1.0));
		if (this.level().isClientSide) {
			if (this.random.nextInt(24) == 0 && !this.isSilent())
				this.level().playLocalSound(this.getX() + 0.5, this.getY() + 0.5, this.getZ() + 0.5, SoundEvents.BLAZE_BURN, this.getSoundSource(), 1 + this.random.nextFloat(), this.random.nextFloat() * 0.7f + 0.3f, false);
			Minecraft client = Minecraft.getInstance();
			if(!this.isSpectator() || (client.player instanceof Player player && player.isSpectator())) {
				if (!client.options.getCameraType().isFirstPerson() || !client.player.equals(this.player)) {
					for (int i = 0; i < 2; i++) {
						this.level().addParticle(ParticleTypes.LARGE_SMOKE, this.getRandomX(0.5), this.getRandomY(), this.getRandomZ(0.5), 0.0, 0.0, 0.0);
					}
				}
			}
		}
		return super.aiStep(null);
	}

	@Override
	public boolean serverAiStep(Object object) {
		if(this.isClient() || this.isSpectator()) {
			if (Utils.clientSettings().keyJump.isDown() && this.isAlive()) {
				Vec3 vec3 = this.getDeltaMovement();
				this.setDeltaMovement(this.getDeltaMovement().add(0.0, (0.3f - vec3.y) * 0.3f, 0.0));
				this.player.hasImpulse = true;
			}
		
			return super.serverAiStep(null);
		}
		
		if (this.<Integer>get(cooldown) > 0)
			this.set(cooldown, this.<Integer>get(cooldown) - 1);
		if (this.canEat(false) && !this.isOnFire() && this.tickCount() % 20 == 0 && this.eatFireBlock())
			this.getFoodData().eat(FoodFactory.createFoodData(1, 0.2f));
		this.tickFlameAttack();
		return super.serverAiStep(null);
	}

	@Override
	public boolean isSensitiveToWater(boolean original) {
		return true;
	}

	@Override
	public boolean isOnFire(boolean original) {
		return this.isCharged();
	}

	public boolean isCharged() {
		return this.<Boolean>get(charge);
	}

	public void setCharged(boolean charged) {
		this.set(charge, charged);
	}

	// Custom Method but uses Vanilla Code from a Goal
	public void tickFlameAttack() {
		int phase = this.<Integer>get(this.phase);
		if (phase == 0 || this.<Integer>get(cooldown) > 0)
			return;
		if (phase <= 4) {
			this.set(cooldown, 6);
			this.set(this.phase, phase + 1);
		} else {
			this.set(cooldown, 100);
			this.setCharged(false);
			this.set(this.phase, 0);
		}
		if (phase > 1) {
			if (!this.isSilent())
				this.level().levelEvent(null, 1018, this.blockPosition(), 0);
			if(!this.isCreative()) {
				FoodData foodData = this.getFoodData();
				foodData.setFoodLevel(foodData.getFoodLevel() - 1);
			}
			for (int i = 0; i < 1; i++) {
				SmallFireball fireball = new SmallFireball(this.level(), this.player, Utils.getFacingImpluse(this.player).normalize());
				fireball.setPos(fireball.getX(), this.getY(0.5) + 0.5, fireball.getZ());
				this.level().addFreshEntity(fireball);
			}
		}
	}
}
```
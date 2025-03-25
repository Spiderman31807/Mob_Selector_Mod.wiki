```
package playasmob;

import net.minecraft.world.level.block.state.BlockState;
import net.minecraft.world.item.component.Consumables;
import net.minecraft.world.item.Items;
import net.minecraft.world.item.ItemStack;
import net.minecraft.world.item.Item;
import net.minecraft.world.food.Foods;
import net.minecraft.world.entity.player.Player;
import net.minecraft.world.entity.EquipmentSlot;
import net.minecraft.world.entity.EntityType;
import net.minecraft.sounds.SoundEvent;
import net.minecraft.nbt.CompoundTag;
import net.minecraft.core.BlockPos;
import net.minecraft.client.renderer.entity.state.SkeletonRenderState;
import net.minecraft.client.renderer.entity.state.EntityRenderState;

public abstract class AbstractSkeletonInfo extends MobInfo {
	public AbstractSkeletonInfo(EntityType type, Class typeClass, Player player, CompoundTag compound) {
		super(type, typeClass, player, compound);
	}

	// Custom Code
	@Override
	public EntityRenderState createState() {
		return new SkeletonRenderState();
	}

	@Override
	public void modifyState(EntityRenderState state) {
		super.modifyState(state);
		if (state instanceof SkeletonRenderState skeletonState) {
			skeletonState.isAggressive = this.isAggressive() && !this.isVisuallySwimming();
			skeletonState.isShaking = this.isShaking();
			skeletonState.isHoldingBow = !this.getMainHandItem().isEmpty() || !this.getOffhandItem().isEmpty();
		}
	}

	@Override
	public Diet getDiet() {
		Diet diet = new Diet();
		diet.addFood(Items.MILK_BUCKET, FoodFactory.createFoodData(6, 1.2f, true)); // Golden Carrot but always Edible
		diet.addFood(Items.BONE_BLOCK, FoodFactory.createConsumeData(2.5f), FoodFactory.createFoodData(10, 1.2f)); // Half Total Hunger + Golden Carrot Sat
		diet.addFood(Items.BONE, true, Foods.BREAD);
		diet.addFood(Items.BONE_MEAL, Consumables.DRIED_KELP, Foods.COOKIE);
		return diet;
	}

	// AbstractSkeleton.class Code
	@Override
	public boolean playStepSound(Object object, BlockPos pos, BlockState state) {
		this.playSound(this.getStepSound(), 0.15f, 1);
		return false;
	}

	public abstract SoundEvent getStepSound();

	@Override
	public boolean aiStep(Object object) {
		boolean shouldBurn = this.isSunBurnTick();
		if (shouldBurn) {
			ItemStack itemstack = this.getItemBySlot(EquipmentSlot.HEAD);
			if (!itemstack.isEmpty()) {
				if (itemstack.isDamageableItem()) {
					Item item = itemstack.getItem();
					itemstack.setDamageValue(itemstack.getDamageValue() + this.random.nextInt(2));
					if (itemstack.getDamageValue() >= itemstack.getMaxDamage()) {
						this.onEquippedItemBroken(item, EquipmentSlot.HEAD);
						this.setItemSlot(EquipmentSlot.HEAD, ItemStack.EMPTY);
					}
				}
				shouldBurn = false;
			}
			if (shouldBurn)
				this.igniteForSeconds(8);
		}
		return super.aiStep(null);
	}

	@Override
	public ItemStack spawnedMainHandStack() {
		return new ItemStack(Items.BOW);
	}

	@Override
	public ItemStack getDefaultProjectile(ItemStack weapon) {
		return new ItemStack(Items.ARROW);
	}

	public boolean isShaking() {
		return this.isFullyFrozen();
	}
}
```
To add custom things to key presses. You need to add a ControllingSeat to the vehicle.  
  
You can create your own Class that extends ControllingSeat.  

In this class the handleInput method gets called.  

This is what my TurretSeat looks like.

```Java
public class TurretSeat extends ControllingSeat {

    public TurretSeat(Double xOffset, Double yOffset, Double zOffset) {
        super(xOffset, yOffset, zOffset);
    }

    @Override
    public void spawnStand(Location base, SpawnedVehicle owningVehicle) {
        super.spawnStand(base, owningVehicle);
        super.getHolder().setMetadata(NBTDataType.PART_DATA.name(), new FixedMetadataValue(Main.getInstance(), this));
        setOwningVehicle(owningVehicle);
    }

    @Override
    public void handleInput(MovementInput input) {
        for (Part part : getOwningVehicle().getPartList()) {
            if (part instanceof Turret) {
                Turret turret = (Turret) part;
                if (input.getRight()) {
                    turret.setRotationOffset(turret.getRotationOffset() + 1);
                } else if (input.getLeft()) {
                    turret.setRotationOffset(turret.getRotationOffset() - 1);
                }
                if (input.getJump()) {
                    boolean contains = false;
                    ItemStack toRemove = null;
                    for (ItemStack item : part.getOwningVehicle().getStorageVehicle().getVehicleTrunk().getContents()) {
                        if (item != null && item.getType() != Material.AIR) {
                            if (item.isSimilar(turret.getAmmo())) {
                                contains = true;
                                toRemove = item.clone();
                                break;
                            }
                        }
                    }
                    if (contains) {
                        ItemStack finalToRemove = toRemove;
                        turret.shoot().thenAccept(shot -> {
                            if (shot) {
                                finalToRemove.setAmount(1);
                                part.getOwningVehicle().getStorageVehicle().getVehicleTrunk().removeItem(finalToRemove);
                            }
                        });
                    }
                }
            }
        }
        getOwningVehicle().update();
    }
}
```
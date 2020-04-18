Create a new Class that extends Part, Colorable, Seat or ControllingSeat  
  
Part will create a new plain part type.  
Colorable will create a colorable part type.  
Seat will create a new empty seat.  
ControllingSeat will create a new seat that listens for input.  
  
The Class should look like this. (This is the Turret part)
  
```Java
@IncludeInSerialize
@Getter
@Setter
@NoArgsConstructor
public class Turret extends Colorable {

    @VPSerializable
    private Integer rotationOffset;
    @VPSerializable
    private Float explosionSize;
    @VPSerializable
    private ItemStack ammo;

    transient private Integer cooldown = 0;

    @Override
    public void spawnStand(Location base, SpawnedVehicle owningVehicle) {
        super.setOwningVehicle(owningVehicle);
        super.setHolder(new CustomArmorStand(base, super.getXOffset(), super.getYOffset(), super.getZOffset())
                .setGravity(false).setVisible(false).setInvulnerable(true).withName("VPPART")
                .setHelmet(getSkinColored()).getArmorStand());
        super.getHolder().setMetadata(NBTDataType.PART_DATA.name(), new FixedMetadataValue(Main.getInstance(), this));
    }

    public Turret(Double xOffset, Double yOffset, Double zOffset, Color color, ItemStack skin, Float explosionSize, ItemStack ammo) {
        super(xOffset, yOffset, zOffset, color, skin);
        this.explosionSize = explosionSize;
        this.ammo = ammo;
    }

    @Override
    public Location applyExtraOffset(Location loc) {
        loc.setYaw(loc.getYaw() + rotationOffset);
        return loc;
    }

    public CompletableFuture<Boolean> shoot() {
        CompletableFuture<Boolean> future = new CompletableFuture<>();
        new BukkitRunnable() {
            @Override
            public void run() {
                if (cooldown == 0) {
                    Fireball fb = (Fireball) getHolder().getWorld().spawnEntity(getHolder().getEyeLocation().add(getHolder().getEyeLocation().getDirection().normalize().multiply(2)), EntityType.FIREBALL);
                    fb.setIsIncendiary(true);
                    fb.setYield(explosionSize);
                    Vector unitVector = new Vector(getHolder().getLocation().getDirection().getX(), 0, getHolder().getLocation().getDirection().getZ()).normalize().multiply(2);
                    cooldown = 5;
                    new BukkitRunnable() {
                        @Override
                        public void run() {
                            if (!fb.isDead()) {
                                fb.setVelocity(unitVector);
                            } else {
                                this.cancel();
                            }
                        }
                    }.runTaskTimer(Main.getInstance(), 1L, 1L);
                    new BukkitRunnable() {
                        @Override
                        public void run() {
                            cooldown = 0;
                        }
                    }.runTaskLater(Main.getInstance(), 100L);
                    future.complete(true);
                }

            }
        }.runTask(Main.getInstance());
        return future;
    }
}
```

Then if you create a new vehicle config you will need edit the vehicleType
```yml
vehicleType: <new vehicle type class>
```

After you have done this, the vehicle should load in using the newly created VehicleType class.
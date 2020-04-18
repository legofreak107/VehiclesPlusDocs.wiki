Create a new Class that extends VehicleType

The Class should look like this.

```Java
    /**
     * The main movement type of the vehicle
     */
    @Getter
    private MovementType movementType = MovementType.LAND;

    /**
     * The friction of the vehicle with the ground/surrounding.
     */
    @Getter
    private MomentumType momentumType = MomentumType.HIGH_FRICTION;

    /**
     * The tilt of the vehicle.
     */
    @Getter
    private TiltType tiltType = TiltType.STEERING;

    /**
     * return the movement type of this VehicleType
     * @return MovementType
     */
    @Override
    public MovementType getMovementType() {
        return movementType;
    }

    /**
     * return the momentum type of this VehicleType
     * @return MomentumType
     */
    @Override
    public MomentumType getMomentumType() {
        return momentumType;
    }

    /**
     * return the tilt type of this VehicleType
     * @return TiltType
     */
    @Override
    public TiltType getTiltType() {
        return tiltType;
    }
```

Then if you create a new vehicle config you will need edit the vehicleType
```yml
vehicleType: <new vehicle type class>
```

After you have done this, the vehicle should load in using the newly created VehicleType class.
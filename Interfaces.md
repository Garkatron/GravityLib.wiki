# Custom Gravity System Interfaces

## 1. `IGravityObject`

This interface represents objects that are affected by custom gravity in the system. It provides methods to manage the vertical gravity scale for objects.

### Methods:
- **`double gravityLib$getYGravityScale()`**  
  Returns the current vertical gravity scale of the object.

- **`void gravityLib$setYGravityScale(double value)`**  
  Sets the vertical gravity scale of the object.

---

## 2. `IGravityWorld`

This interface extends `IGravityObject` and represents worlds affected by custom gravity. It includes additional methods to manage the entity jump force in the world.

### Methods:
- **`double gravityLib$getEntityJumpForce()`**  
  Retrieves the current jump force applied to entities in the world.

- **`void gravityLib$setEntityJumpForce(double value)`**  
  Sets a new jump force value for entities in the world.

---

## 3. `ILivingEntity`

This interface provides methods to control entity-specific properties, such as jump force and fall damage reduction.

### Methods:
- **`boolean gravityLib$isJumping()`**  
  Checks if the entity is currently jumping.

- **`double gravityLib$getJumpForce()`**  
  Gets the current jump force for the entity.

- **`void gravityLib$setJumpForce(double value)`**  
  Sets the jump force for the entity.

- **`float gravityLib$getDamageReductionFactor()`**  
  Gets the factor that modifies the entity's fall damage.

- **`void gravityLib$setDamageReductionFactor(float factor)`**  
  Sets the factor to modify the entity's fall damage.

- **`float gravityLib$getBaseReductionOffset()`**  
  Retrieves the base reduction offset for the entity's fall damage.

- **`void gravityLib$setBaseReductionOffset(float offset)`**  
  Sets the base reduction offset for the entity's fall damage.

---

## Usage Example

These interfaces allow for the modification of how gravity and jump physics work for entities and worlds in the custom gravity system. By implementing these interfaces in relevant classes, you can control the vertical movement, fall damage, and jump behavior of entities, as well as adjust gravity properties for entire worlds.

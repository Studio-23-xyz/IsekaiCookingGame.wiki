# Code Convention

## Naming Conventions

In general, we follow the C# naming conventions. Variable names and method names should be written in camel case, with the first letter in lowercase, while class names and other type names should be written in Pascal case, with the first letter in uppercase. Constants should be written in uppercase with underscores separating words.

### Examples
```C#
// Variable names
int playerHealth;
string playerName;

// Method names
void MovePlayer();
bool IsPlayerAlive();

// Class names
public class PlayerController {}
public class EnemyBehavior {}

// Constants
const int MAX_HEALTH = 100;
const float GRAVITY = 9.81f;
```

## Best Practices

### DRY Principle

We follow the DRY (Don't Repeat Yourself) principle. This means that we avoid duplicating code as much as possible. If we find ourselves copying and pasting code, we consider refactoring to eliminate the duplication.

### Single Responsibility Principle

We also follow the Single Responsibility Principle. This means that each class or method should have one responsibility. If a class or method is doing too many things, we consider refactoring to split it into smaller, more focused classes or methods.

### Open Close Principle

We also strive to follow the Open Close Principle. This means that classes and methods should be open for extension but closed for modification. We use interfaces and abstract classes to create flexible, extensible code that can be easily modified without breaking existing functionality.

## Examples

// Good example - follows DRY and SRP principles

```C#
public class PlayerController : MonoBehaviour
{
public float speed = 10f;
public float jumpHeight = 5f;

private Rigidbody rb;

private void Start()
{
    rb = GetComponent<Rigidbody>();
}

private void Update()
{
    MovePlayer();
    JumpPlayer();
}

private void MovePlayer()
{
    float horizontal = Input.GetAxis("Horizontal");
    float vertical = Input.GetAxis("Vertical");

    Vector3 movement = new Vector3(horizontal, 0f, vertical) * speed * Time.deltaTime;

    rb.MovePosition(transform.position + movement);
}

private void JumpPlayer()
{
    if (Input.GetButtonDown("Jump"))
    {
        rb.AddForce(Vector3.up * jumpHeight, ForceMode.Impulse);
    }
}

}
```
// Bad example - violates DRY and SRP principles
```C#
public class PlayerController : MonoBehaviour
{
public float speed = 10f;
public float jumpHeight = 5f;

private Rigidbody rb;

private void Start()
{
    rb = GetComponent<Rigidbody>();
}

private void Update()
{
    float horizontal = Input.GetAxis("Horizontal");
    float vertical = Input.GetAxis("Vertical");

    Vector3 movement = new Vector3(horizontal, 0f, vertical) * speed * Time.deltaTime;

    rb.MovePosition(transform.position + movement);

    if (Input.GetButtonDown("Jump"))
    {
        rb.AddForce(Vector3.up * jumpHeight, ForceMode.Impulse);
    }
}
}
```

In the good example, the `PlayerController` class has two methods that each have a single responsibility. The `MovePlayer` method handles movement, while the `JumpPlayer` method handles jumping. In the bad example, both movement and jumping are handled in the `Update` method, violating the SRP and DRY principles.

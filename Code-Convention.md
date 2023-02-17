# Code Convention

## Best Practices

In general, we follow the C# naming conventions. 

* public variable name, method names, class names, structure name, enum name  should be written in Pascal case start with the first letter in uppercase. 
* private field should be written in camel case start with (_) underscore.
* private variable names should be written in camel case start with lowercase.
* Constants should be written in uppercase with underscores separating words.
* To show variable in inspector use [SerializedField] before private variable, do not make them public unless you want to access them from other script.
* You may use [ReadOnly] or [HideInInspector] property drawer before public variable if you want to disable or hide them in inspector.



### Examples
```C#
// Variable names
[SerializedField] private int playerHealth;
private string playerName;
[HideInInspector] public bool IsDead;
private float _count;

// Method names
void MovePlayer();
bool IsPlayerAlive();

// Class names
public class PlayerController {}
public enum EnemyType {}


// Constants
const int MAX_HEALTH = 100;
const float GRAVITY = 9.81f;
```



### DRY Principle

We follow the DRY (Don't Repeat Yourself) principle. This means that we avoid duplicating code as much as possible. If we find ourselves copying and pasting code, we consider refactoring to eliminate the duplication.

### Single Responsibility Principle

We also follow the Single Responsibility Principle. This means that each class or method should have one responsibility. If a class or method is doing too many things, we consider refactoring to split it into smaller, more focused classes or methods.


#### Good example - follows DRY and SRP principles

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
#### Bad example - violates DRY and SRP principles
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


### Open Close Principle

We also strive to follow the Open Close Principle. This means that classes and methods should be open for extension but closed for modification. We use interfaces and abstract classes to create flexible, extensible code that can be easily modified without breaking existing functionality.

### Example Without using the Open-Closed Principle

```csharp
public class Invoice
   {        
       public double GetInvoiceDiscount(double amount, InvoiceType invoiceType)
       {
           double finalAmount = 0;
           if (invoiceType == InvoiceType.FinalInvoice)
           {
               finalAmount = amount - 100;
           }
           else if (invoiceType == InvoiceType.ProposedInvoice)
           {
               finalAmount = amount - 50;
           }
           return finalAmount;
       }
   }
   public enum InvoiceType
   {
       FinalInvoice,
       ProposedInvoice
   };
```

The problem is if here another InvoiceTpe enum case is arise then firstly we have to rewrite GetInvoiceDiscount method once again and secondly our QA team have to test the same functionally again. This is vary bad practice in development.


### Example following Open-Closed Principle 

```csharp
public class Invoice
   {
       public virtual double GetInvoiceDiscount(double amount)
       {
           return amount - 10;
       }
   }
   
   public class FinalInvoice : Invoice
   {
       public override double GetInvoiceDiscount(double amount)
       {
           return base.GetInvoiceDiscount(amount) - 50;
       }
   }
   public class ProposedInvoice : Invoice
   {
       public override double GetInvoiceDiscount(double amount)
       {
           return base.GetInvoiceDiscount(amount) - 40;
       }
   }
```




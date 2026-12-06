# Ex.No: 10 – IMPLEMENTATION OF Escape from Enemy – 2D AI Chase Game

**DATE:** 06-12-2026

**REGISTER NUMBER:** 212225230276

## AIM:

To develop a 2D AI-based enemy chase game using Unity, in which the player must reach the destination while avoiding an enemy controlled by Artificial Intelligence.

## ALGORITHM:

1. Start the Unity game development environment.
2. Create a new 2D game project.
3. Create a player object and an enemy object.
4. Implement player movement using keyboard controls.
5. Set a detection radius for the enemy.
6. Calculate the distance between the player and the enemy.
7. If the player enters the enemy's detection radius, the enemy follows the player.
8. If the player is outside the detection radius, the enemy remains stationary.
9. If the enemy touches the player, display the Game Over message.
10. If the player reaches the destination, display the You Win message.
11. Run and test the game.
12. Stop.

## PROGRAM:

### 1. PlayerController.cs

```csharp
using UnityEngine;

public class PlayerController : MonoBehaviour
{
    public float speed = 5f;

    void Update()
    {
        float x = Input.GetAxis("Horizontal");
        float y = Input.GetAxis("Vertical");

        Vector2 movement = new Vector2(x, y);

        transform.Translate(
            movement * speed * Time.deltaTime
        );
    }
}
```

### 2. EnemyAI.cs

```csharp
using UnityEngine;

public class EnemyAI : MonoBehaviour
{
    public Transform player;

    public float speed = 3f;
    public float detectionRange = 5f;

    void Update()
    {
        float distance = Vector2.Distance(
            transform.position,
            player.position
        );

        if (distance < detectionRange)
        {
            Vector2 direction =
                (player.position - transform.position).normalized;

            transform.position = Vector2.MoveTowards(
                transform.position,
                player.position,
                speed * Time.deltaTime
            );
        }
    }
}
```

### 3. Goal.cs

```csharp
using UnityEngine;

public class Goal : MonoBehaviour
{
    private void OnTriggerEnter2D(Collider2D other)
    {
        if (other.CompareTag("Player"))
        {
            Debug.Log("YOU WIN!");
        }
    }
}
```

### 4. GameOver.cs

```csharp
using UnityEngine;

public class GameOver : MonoBehaviour
{
    private void OnCollisionEnter2D(Collision2D collision)
    {
        if (collision.gameObject.CompareTag("Player"))
        {
            Debug.Log("GAME OVER!");
        }
    }
}
```

## OUTPUT:

<img width="1672" height="941" alt="Ai for games miniporj" src="https://github.com/user-attachments/assets/ab655f68-5ce8-40a7-b8c7-c87576d84452" />


## RESULT:

Thus, the 2D game titled **"Escape from Enemy"** was successfully developed using Unity and implemented using Artificial Intelligence technology through distance-based enemy detection and pursuit AI.

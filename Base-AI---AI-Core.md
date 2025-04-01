# Intro
This is the foundation of AI for other developers to build off of.

# AIBase
> Located at Assets > Programming > Enemies > Core > AIBase. It also contains the **AIState** and **AITier**.


## Variables

<details>
<summary>Variable explanations</summary>

```csharp
[SerializeField]
protected float maxSpeed
```
The fastest speed the AI can move; this is the default move speed the AI will use unless stunned or under any effect.

---

```csharp
protected float currentSpeed
```
What the agent's speed is constantly set to. Changing this value will change the Agent speed.

---

```csharp
[SerializeField]
protected AIState currentAIState
```
This controls the AI Thinking. To change the value, use the ChangeState(AIState newState) function to trigger the event properly.

---

```csharp
protected NavMeshAgent agent
```
It is a reference to the attached NavMeshAgent. This is currently used to set the agent's speed.

</details>

## Events
<details>
<summary>Event explanations</summary>


```csharp
public delegate void EntityEventHandler(Transform EntityTransform)
```
A custom event Action that passes a Transform to the event. (I do not know why I don't just use Action<Transform>.) [We do not question it]

---

```csharp
public event EntityEventHandler onDeath
```
This event is called before the AI gets removed from the game. Transform is passed as a parameter.

---

```csharp
public event EntityEventHandler onSpawn
```
This event is called OnStart of the object. Transform is passed as a parameter.

---

```csharp
public event Action<AIState> onStateChanged
```



</details>



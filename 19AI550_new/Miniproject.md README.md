# Ex.No: 10 – Design and Implementation of Treasure Hunt Game Using Reinforcement Learning in Unity

### DATE: 08/12/2026

### REGISTER NUMBER : 212225040236

### AIM:

To write a program to design a Treasure Hunt game and train an AI agent using Reinforcement Learning in Unity to collect treasures and avoid obstacles.

### Installation Required

```bash
1. Check whether the system has Python 3.10.0 installed.

2. Open Command Prompt and create and activate Python virtual environment:
   python -m venv venv
   venv\Scripts\activate

3. Install the required packages:
   pip install numpy==1.23.5 scipy==1.10.1 h5py==3.8.0 protobuf==3.20.*

4. Install ML-Agents:
   pip install mlagents==0.28.0

5. Install PyTorch:
   pip install torch torchvision torchaudio

6. Check ML-Agents version and available commands:
   pip show mlagents
   mlagents-learn --help
```

### Algorithm:

```text
1. Create a new 3D Unity project.

2. Create a Plane:
   Right-click Hierarchy → 3D Object → Plane.

3. Create an Agent:
   Select GameObject → 3D Object → Sphere.
   Rename it as TreasureAgent.

4. Add Rigidbody component to the Agent:
   Inspector → Add Component → Physics → Rigidbody.

5. Create a Treasure:
   Select GameObject → 3D Object → Cube.
   Rename it as Treasure.

6. Create obstacles using Cube objects and place them on the plane.

7. Create an empty GameObject and rename it as GameManager.

8. Install ML-Agents in Unity:
   Window → Package Manager → Add package by name.
   Enter com.unity.ml-agents and click Install.

9. Create a new C# script named TreasureAgent.cs.

10. Attach the TreasureAgent.cs script to the TreasureAgent object.

11. In the Inspector window, assign:
    Rigidbody: Agent Rigidbody
    Treasure Transform: Treasure
    Force Multiplier: 10
    Max Step: 500

12. Add Behavior Parameters component:
    Behavior Name: TreasureHunt
    Vector Observation: 8
    Action Space: Continuous
    Continuous Actions: 2

13. Add Decision Requester:
    Add Component → ML Agents → Decision Requester.
    Set Decision Period to 5.

14. Create a Config folder inside the project and create TreasureHunt.yaml.

15. Open Command Prompt and run the training command:
    mlagents-learn "C:\Users\YourName\TreasureHunt\Config\TreasureHunt.yaml" --run-id=TreasureHunt_001 --train --no-graphics

    Note: Replace the path with the actual location of your YAML file.

16. Open Unity and click the Play button to start training.

17. Observe how the AI agent learns to reach the treasure.

18. Run TensorBoard in Command Prompt:
    tensorboard --logdir results

19. Open the localhost URL displayed in Command Prompt to view the training results.
```

### Program:

```text
1. File : TreasureAgent.cs

using UnityEngine;
using Unity.MLAgents;
using Unity.MLAgents.Sensors;
using Unity.MLAgents.Actuators;

public class TreasureAgent : Agent
{
    public Rigidbody rBody;
    public Transform treasureTransform;
    public float forceMultiplier = 10f;

    public override void Initialize()
    {
        if (rBody == null)
            rBody = GetComponent<Rigidbody>();
    }

    public override void OnEpisodeBegin()
    {
        // Reset agent velocity and position
        rBody.velocity = Vector3.zero;
        rBody.angularVelocity = Vector3.zero;

        transform.localPosition =
            new Vector3(0, 0.5f, 0);

        // Move treasure to a random location
        float range = 4.0f;

        treasureTransform.localPosition =
            new Vector3(
                Random.Range(-range, range),
                0.5f,
                Random.Range(-range, range)
            );
    }

    public override void CollectObservations(VectorSensor sensor)
    {
        // Treasure position (3 floats)
        sensor.AddObservation(
            treasureTransform.localPosition
        );

        // Agent position (3 floats)
        sensor.AddObservation(transform.localPosition);

        // Agent velocity (2 floats)
        sensor.AddObservation(rBody.velocity.x);
        sensor.AddObservation(rBody.velocity.z);

        // Total observations = 8
    }

    public override void OnActionReceived(ActionBuffers actions)
    {
        // Continuous actions for movement
        float moveX = Mathf.Clamp(
            actions.ContinuousActions[0], -1f, 1f
        );

        float moveZ = Mathf.Clamp(
            actions.ContinuousActions[1], -1f, 1f
        );

        Vector3 controlSignal =
            new Vector3(moveX, 0, moveZ);

        rBody.AddForce(
            controlSignal * forceMultiplier
        );

        // Calculate distance to treasure
        float distance = Vector3.Distance(
            transform.localPosition,
            treasureTransform.localPosition
        );

        // Reward when treasure is collected
        if (distance < 1.2f)
        {
            SetReward(1.0f);
            EndEpisode();
        }

        // Penalty if agent falls off the plane
        if (transform.localPosition.y < -1f)
        {
            SetReward(-1.0f);
            EndEpisode();
        }

        // Small time penalty
        AddReward(-0.001f);
    }

    // Keyboard control for testing
    public override void Heuristic(in ActionBuffers actionsOut)
    {
        var continuous = actionsOut.ContinuousActions;

        continuous[0] = Input.GetAxis("Horizontal");
        continuous[1] = Input.GetAxis("Vertical");
    }
}


2. Create a "TreasureHunt.yaml" file (create a Config folder inside your project) and attach the following code:

behaviors:
  TreasureHunt:
    trainer_type: ppo
    hyperparameters:
      batch_size: 1024
      buffer_size: 10240
      learning_rate: 3.0e-4
      beta: 5.0e-3
      epsilon: 0.2
      lambd: 0.95
      num_epoch: 3
    network_settings:
      normalize: false
      hidden_units: 128
      num_layers: 2
    reward_signals:
      extrinsic:
        gamma: 0.99
        strength: 1.0
    max_steps: 500000
    time_horizon: 64
    summary_freq: 10000
```

### Output:
<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/ec357177-253e-4efc-8c40-e6d3ee6a8fee" />


### Result:

Thus, the Treasure Hunt game was successfully designed in Unity, and the AI agent was trained to collect treasures using Reinforcement Learning.

### Installation and Workflow
https://docs.google.com/document/d/1rv3udoNkd7chzT9CftV121htS6r8RA4K9aCDctQpDj8/edit?usp=sharing

## Project Structure
### Gameplay Scene
The Gameplay scene contains 9 prefabs (ex. Part02), each of which has a Transform to represent the anchor point and a ScenePartLoader script. The script is responsible for detecting when the player is within a certain distance of the anchor point. When the player is near the anchor point, the script additively loads the corresponding Part0* scene. 

## Features
### Kayak
1. Copy the material from the Low Poly Modular Terrain and add it to the _Project/Features/Kayak
2. Change the copied material's shader to the ColorSpreader shader. 
3. Drag and drop both the new material and the ColorSpread.cs script on to affected terrains.
4. Change the center point and trigger distance in the ColorSpread.cs script. 

## Multiplayer
1. Load in the Gameplay scene in the hierarchy. It loads the scenes Part01 and Part04 for testing as well as has the Network Manager
2. Create a Prefab with a NetworkIdentity and NetworkTransform. Reference Assets/_Project/Features/Canoe. Be sure to change its layer to Interactable.
3. The PlayerInteract.cs script allows the player to interact with any Interactable object by facing it and clicking it
3a. It sends a message with the player's gameobject calling the Interactable object's RespondToInteraction function. This function will be ran by the Server's player instance (on the Server the code has full authority to affect other game objects or use RpcRespond)
```
// PlayerInteract.cs
    [Command]
    private void CmdInteract(GameObject target)
    {
        target.SendMessage("RespondToInteraction", gameObject);
    }
```
4. Be sure to extend the NetworkInteractable class if appropiate. The class implements the RespondToInteraction function
5. Using [ClientRpc] allows the Server to send a message to all Clients.
```
// CanoeInteractable.cs
    private void RpcRespond(GameObject player)
    {
        Vector3 velocity = gameObject.transform.position - player.transform.position;
        GetComponent<Rigidbody>().AddForce(velocity.normalized, ForceMode.Impulse);
    }
``` 

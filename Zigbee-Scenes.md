## What are Zigbee Scenes and Why you should use them?

Zigbee Scenes is a feature in Zigbee networks that enables the user to set predefined states for a specific device or group of devices using a single command.

### Home Assistant vs Zigbee Scenes

Consider the scenario of wanting to activate a scene with five lights, each with specific brightness and color settings.

* Home Assistant Scene: In this scenario, Home Assistant would send approximately 15 commands to the Zigbee network, comprising of Turn On, Set Brightness, and Set Color for each of the five lights. This could potentially result in network overload/flooding and may lead to the scene not being fully applied, with some lights remaining off or having incorrect brightness and color settings.

* Zigbee Scene: On the other hand, Home Assistant would only send a single command to the Zigbee network, which would activate the desired scene in a specific Zigbee group. This method is less resource-intensive and reduces the possibility of network issues, making it a more reliable and efficient solution for controlling multiple devices.


## How to use Zigbee Scenes in Home Assistant

The ZHA (Zigbee Home Automation) integration currently lacks a user interface for the implementation of Zigbee Scenes. As a result, the service dev tool must be used. (explanation below)
 
In order to utilize Zigbee Scenes, you will have to create a Zigbee Group first.


## Create a Zigbee Group

1. Go to Settings -> Devices & Services and Press Configure on your ZHA Integration:

![Screenshot 2023-02-01 at 11 48 37](https://user-images.githubusercontent.com/630000/216022566-c85756be-75ce-414e-a1a8-c5e2447dec9d.png)


2. Choose Groups on Top:

![Screenshot 2023-02-01 at 11 51 16](https://user-images.githubusercontent.com/630000/216023222-9b16c017-c9cb-469e-bc78-85754b552ea4.png)


3. Press Create Group button on the bottom right corner:

![Screenshot 2023-02-01 at 11 54 47](https://user-images.githubusercontent.com/630000/216023784-e89f9419-9cfc-4b54-8850-f8af6020e1a3.png)


4. Enter the group name and select the devices that should be part of the group:

![Screenshot 2023-02-01 at 11 57 04](https://user-images.githubusercontent.com/630000/216024573-facd0dad-fe3d-442b-9382-97168fe6918e.png)


5. Press Create Group button on the bottom of the page:

![Screenshot 2023-02-01 at 11 59 47](https://user-images.githubusercontent.com/630000/216024972-5f08b79d-f9be-41ec-be61-cbb1cd750683.png)


6. The Group is successfully created:

![Screenshot 2023-02-01 at 12 03 06](https://user-images.githubusercontent.com/630000/216028734-e5025db9-d9b8-4a63-850a-c92b71b5e967.png)

Save the Group Id, you will need it for the Zigbee Scene.


***


## Set your devices to the desired state

Before creating the Zigbee Scene you need to set your devices in the Group to the desired state.

For example: 

We want Bathroom Light to be On with 70% brightness:

![Screenshot 2023-02-01 at 15 04 58](https://user-images.githubusercontent.com/630000/216064642-8cab296b-54d2-4a3e-8646-2bc271cc7c79.png)


And Balcony Light to be On with 30% brightness:

![Screenshot 2023-02-01 at 15 05 56](https://user-images.githubusercontent.com/630000/216064863-cf069032-d781-483c-b71b-dfa229db8e7d.png)


Once desired states are set, you can move to the scene creation.


***


## Add/Save/Remove Zigbee Scene

To create a Zigbee Scene, go to Developer Tools -> Services and press Go To YAML Mode button:

![Screenshot 2023-02-01 at 15 10 25](https://user-images.githubusercontent.com/630000/216066114-a981cd3a-6d14-4e44-abd4-3578e18a4d67.png)

Copy this code to the Call Service editor:

### Add Scene
```yaml
service: zha.issue_zigbee_group_command
data:
  cluster_type: in
  cluster_id: 5
  group: 0x0015 # group id
  command: 0 # add new scene
  args:
    - 0x0015 # group id
    - 1 # scene id
    - 0 # transition time (in 0/10th seconds)
    - Good morning # scene name
```

It should look something like this:

![Screenshot 2023-02-01 at 15 18 03](https://user-images.githubusercontent.com/630000/216067820-26a4dc41-7195-4779-840d-d79bb783efea.png)

Update the payload according to your configuration, you have to modify the following group and args:
* group id - in my case 0x0015, the group that I've created previously.
* scene id - must be a unique number for each scene in each Zigbee Group.
* transition time - in seconds between 0 and 10.
* scene name - string value. 

Press `Call Service` button, if your command is succeeded you should see a green check mark:

![Screenshot 2023-02-01 at 15 34 59 1](https://user-images.githubusercontent.com/630000/216072763-31e09399-1f17-4c61-a1a3-31288460ef76.png)



After scene creation, you need to save the state of the devices in the group to the scene.

For this you have to use this command:

> Update group id and scene id according to your configuration.

### Save Scene
```yaml
service: zha.issue_zigbee_group_command
data:
  cluster_type: in
  cluster_id: 5
  group: 0x0015 # group id
  command: 4 # store state in scene
  args:
    - 0x0015 # group id
    - 1 # scene id
```

Press `Call Service` button, if your command is succeeded you should see a green check mark:

![Screenshot 2023-02-01 at 15 47 28](https://user-images.githubusercontent.com/630000/216075523-03e6aa7c-c29a-478a-bacd-f7cfdad6af08.png)



If you want to check if your scene is working, use the Recall command.

> Update group id and scene id according to your configuration.

### Recall Scene
```yaml
service: zha.issue_zigbee_group_command
data:
  cluster_type: in
  cluster_id: 5
  group: 0x0015 # group id
  command: 5 # recall scene
  args:
    - 0x0015 # group id
    - 1 # scene id
    - 0 # optional: override transition time (in 1/10th seconds)
```



If you want to delete the specific scene use the remove command.

> Update group id and scene id according to your configuration.

### Remove Scene
```yaml
service: zha.issue_zigbee_group_command
data:
  cluster_type: in
  cluster_id: 5
  group: 0x0015 # group id
  command: 2 # remove scene
  args:
    - 0x0015 # group id
    - 1 # scene id
```



If you want to delete all scenes use the remove all command.

> Update group id and scene id according to your configuration.

### Remove All Scenes
```yaml
service: zha.issue_zigbee_group_command
data:
  cluster_type: in
  cluster_id: 5
  group: 0x0015 # group id
  command: 3 # remove all scenes
  args:
    - 0x0015 # group id
```


***



## Recall Zigbee Scene

There are at least two options to recall the Zigbee Scenes.
1. Using Automation
2. Using Script


### Using Automation

Go to Settings -> Automation & Scenes, select `Automations` tab and press `Create Automation` button.

Choose what should be your trigger and in Actions choose `Call a service` and switch to `Edit in YAML`:

![Screenshot 2023-02-01 at 16 28 30](https://user-images.githubusercontent.com/630000/216086996-1df712c5-09ce-4ecb-a4c3-09e2165c6baf.png)


Enter the [Recall Scene](#recall-scene) code from the example above and press Save button.

![Screenshot 2023-02-01 at 16 32 19](https://user-images.githubusercontent.com/630000/216088599-867600c3-7038-4b18-9b31-bfe8c0b47d98.png)



### Using Script

Go to Settings -> Automation & Scenes, select `Scripts` tab and press `Create script` button.

Enter Name, and keep Mode as Single. In Actions choose `Call a service` and switch to `Edit in YAML`.

Enter the [Recall Scene](#recall-scene) code from the example above and press `Save Script` button.

![Screenshot 2023-02-01 at 16 38 52](https://user-images.githubusercontent.com/630000/216089289-ff2fe5ef-d861-4df1-b0a5-40e7b24b9d62.png)

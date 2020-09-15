# **ChatRoom App**

1. ## **ChatRoomList**

### `Design`
<img src="https://github.com/monesa-git/Advanced-Android-Projects/blob/master/ChatApp/ChatRoomList.jpeg" width="200" height="395"><br>
[ChatRooms](../blob/master/ChatApp/ChatRoomList.jpeg)

As shown in the above screenshot link, there is a Create Chat Room Button and a Recycler view for the Chat Room List

1. Create Chat Room Button

Create Chat Room Button opens a new activity "Create ChatRoom" as shown in the below screenshot link. Here the user can enter the name of the new chat room and click on create. Once the users click on the create it will validate if the same chatroom is present in the firebase. If the same chat room name present in the firebase then it will throw an alert box asking for the user to change the name and then create it.

[Create New Chat Room](C../blob/master/ChatApp/Create Chat Room.jpeg)

2. Recycler view for ChatRoom List

Displays the list of chatrooms available in the recycler view.

### `Implementation`

> * Once the user logs in then the ChatRoom opens up. 
> * A logged-in user can see the list of the current chatrooms in the system in the recycler view. 
> * A user can able to join a chat room from this screen.
> * A user can also create a new chatroom by clicking on the Create New Chat Room Button.
> * When the user clicks on the chat room, it means that the user is online in that chatroom and the list of online users are displayed when the view users in the message activity are clicked.

### `Data Design`

We have used Google Firestore as our Database. The name of our project in the Firestore is ChatApp.
`Collection Name : ChatRoomList`
`Document : (ChatRoomName)`

Once the user clicks on Create in the Chat Room Create Activity, the Chat Room Name gets saved as a document under the collection ChatRoomList. The below screenshot shows the details of the collection and the documents in the Firebase.

[ChatRoomFirestore](../blob/master/ChatApp/ChatRoomFirestore.png) 

For Current Online Users

`Collection : ChatRoomList`
`Document : (ChatRoomName)`
`Collection : CurrentViewers`
`Document : (User ID)`

The current users will be saved in the above format. Once a user leaves the chat room the user information will be deleted from the CurrentViewers document. The below screenshot shows the details of the collection and the documents in the Firebase.

# Have to add current users screenshot

2. ## **ChatRooms**

### `Design`

[ChatRoomMessages](../blob/master/ChatApp/ChatRoomMessages.jpeg)

As shown in the above screenshot link, this section is for the users to see the messages, post a message, and see who is currently online and also like a message.

### `Implementation`

1. Once the logged-in user clicks on a ChatRoom. The selected ChatRoom opens up and the user can do the following as listed below
> * The user can read the messages posted by the other users
> * All messages will have the profile picture, name of the user who posted the message, message posted time, a like button for the message by default.
> * The user can like a message.
> * The user can view how many people have liked the message.
> * The user can post a new message
> * The user can delete a message if it was posted by the user
> * The user can view a list of online users in that chatroom by clicking on View Users Button

Clicking on the View Users button will display the Current Viewers Activity as shown in the screenshot below.

# Have to upload the current users page activity

### `Data Design`

We have used Google Firestore as our Database. The name of our project in the Firestore is ChatApp.
`Collection : ChatRoomList`
`Document : (ChatRoomName)`
`Collection : Messages`
`Document : (userid + messagetime)`

As mentioned above the messages are stored in the Messages collection with a document ID that comprises userid + messagetime. We have followed this approach because we need to track how many users have liked the message and update the field accordingly. ChatMessageDetails class is used for saving all the details related to the messages. The below screenshot displays the details of the collection and the documents and the fields associated with it.

[ChatRoomMessagesFirestore](../blob/master/ChatApp/MessageDetailsFirestore.png)




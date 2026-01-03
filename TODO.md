# TODO: Add Friends List with Private Chats, Video Off Button, and Photo Sending

## Steps to Complete
- [ ] Import Firebase Storage in home.html
- [ ] Add currentChatId variable to track selected friend chat
- [ ] Make friends list items clickable to set currentChatId and load private messages
- [ ] Update loadMessages to load messages for currentChatId instead of global
- [ ] Update sendMessage to use currentChatId
- [ ] Add video off button in call container to toggle video on/off
- [ ] Add photo button in message input container to select and send photos
- [ ] Update displayMessage to handle photo messages
- [ ] Test private chats, video toggle, and photo sending

## Additional Task: Show Friend List as Main Page
- [x] Hide chat container initially on home.html
- [x] Show chat container when a friend is clicked
- [x] Add back button in chat to return to friends list
- [x] Update openChat function to show chat
- [x] Add event listener for back button to hide chat

## Additional Task: Add Accept and Reject Options for Friend Requests
- [x] Add Reject button next to Accept button in friend requests list
- [x] Implement rejectRequest function to delete the friend request

## Progress Tracking
- Started: Plan confirmed by user
- Completed: Friend list as main page implemented, accept/reject options added
- Status: In progress

### [samuelthomas2774/ui](https://github.com/samuelthomas2774/betterdiscordapp/tree/ui)

#### Components

Component                       | Selector works    | Filter works  | Data attributes work
--------------------------------|-------------------|---------------|-----------------------
Message                         | No                | Yes           | Yes
MessageContent                  | No                | Yes           | N/A
Spoiler                         | Yes               | Yes           | N/A
MessageAccessories              | Yes               | N/A           | N/A
MessageGroup                    | No                | N/A           | Yes
ImageWrapper (Image)            | Yes               | Yes           | Yes
ChannelMember (MemberListItem)  | Yes               | No            | Yes
NameTag (function)              | Yes               | N/A           | N/A
Guild                           | No                | Yes           | Yes
Channel                         | Yes               | N/A           | Yes
ChannelTextArea                 | Yes               | N/A           | N/A
GuildTextChannel (TextChannel)  | Yes               | Yes           | Yes
GuildVoiceChannel (VoiceChannel) | Yes               | Yes           | Yes
DirectMessage (PrivateChannel)  | No                | Yes           | Yes
UserProfileModal (UserProfileBody) | Yes            | Yes           | Yes
UserPopout                      | Yes               | Yes           | Yes
UploadArea                      | Yes               | N/A           | N/A

#### Patches

- [x] 24Hour
    - [x] TimeFormatter.calendarFormat
- [x] BlockedMessages
    - [x] MessageListComponents.BlockedMessageGroup
    - [x] MessageActions.receiveMessage
- [x] ColoredText
    - [x] MessageContent.component.prototype.render
- [x] E2EE
    - [x] Dispatcher.dispatch
    - [x] MessageContent.component.prototype.render
    - [x] MessageContent.component.prototype.render props.children
    - [x] ImageWrapper.component.prototype.render
    - [x] ChannelTextArea.component.prototype.render
    - [x] ChannelTextArea.component.prototype.handleSubmit
- [x] EmoteModule
    - [x] MessageAccessories.component.prototype.render
    - [x] MessageContent.component.prototype.render props.children
    - [x] MessageActions.sendMessage
    - [x] MessageActions.editMessage
    - [x] Spoiler.component.prototype.render props.children.props.children
- [ ] KillClyde
    - [ ] MessageActions.sendBotMessage
- [x] TrackingProtection
    - [x] TrackingModule.track
- [ ] PackageInstaller
    - [ ] UploadArea.component.prototype.handleDrop (not tested)
- [x] Autocomplete
    - [x] ChannelTextArea.component.prototype.render
- [x] DiscordContextMenu
    - [x] ContextMenus.openContextMenu
- [x] ProfileBadges
    - [x] Message.component.prototype.render
    - [x] ChannelMember.component.prototype.render
    - [x] PatchedNameTag
    - [x] UserProfileModal.component.prototype.renderBadges

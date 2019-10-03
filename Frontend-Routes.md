#### Component Structure:
  * `Root`
    * `App`
      * Main, Login/Signup, and UserNavigation; these routes are expanded upon below

#### Main
  * `/`
    * `NavBar`
    * `Landing`
    * `Footer`

#### Login/Signup
  * `/login`
    * `SessionForm`
  * `/signup`
    * `SessionForm`

#### UserNavigation
  * `/channels`
    * `ServerIndex`
      * `ServerItem`
    * `DMIndex`
      * `DMItem`
  * `/channels/:serverId`
    * `ServerShow`
      * `ChannelIndex`
        * `ChannelItem`
  * `/channels/:serverId/:channelId`
    * `ChannelShow`
      * `MessageIndex`
        * `MemberItem`
        * `MessageShow`
        * `CreateMessageForm`
      * `MemberIndex`
        * `MemberItem`
___
Note: `DMItem` goes directly to `/channels/:serverId/:channelId` to display messages. There is only one "channel", and the `MemberIndex` need not be rendered.
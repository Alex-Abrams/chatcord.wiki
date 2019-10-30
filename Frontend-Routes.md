The components are organized as follows:

* `Root`
   * `App`

The following routes are defined in `App` and will render all the necessary components:

* `/`
  * `home`

* `/login`
  * `SessionForm`

* `/signup`

  * `SessionForm`

* `/signup`

  * `SessionForm`

* `/servers`

  * `ServerIndex`
      
      * `ServerIndexItem`
      
      * `ServerForm`

      * `Create / Join Server`

      * `ProfileBar`
 
      * `Logout`

* `/servers/:serverId/channels
    * `ChannelIndex`
      * `ChannelShow` 
    * `ChannelForm`

* `/servers/:serverId/channels/:channel_id` 
    * `CommentIndex`
    * `CommentForm`
    * `FofflineIndex`







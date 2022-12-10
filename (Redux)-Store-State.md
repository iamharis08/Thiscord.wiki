```
{

  session: {
    user: {
      id: int,
      username: str,
      first_name: str,
      last_name: str,
      email: str,
      password: str
    }
  },

  servers: {
    current_server: {
      id: int,
      name: str,
      owner_id: int,
      private: bool,
      channels: {},
      current_channel: {}

    },
    all_joined_servers: {}
  },

  channels: {
    current_channel: {
      id: int,
      name: str,
      server_id: int,
      messages: {}
    },
    current_server_channels: {}
  },

  direct_message_servers: {
    current_private_server: {
      id: int,
      users: {},
      messages: {}
    },
    all_user_private_servers: {}
  },

  messages: {
    message: {
      id: int,
      message: str,
      server_id: int,
      channel_id: int
    }
  }

}
```
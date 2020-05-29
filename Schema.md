# Schema


## Users
|column_name     |data_type |details                      |
|----------------|----------|-----------------------------|
|id              |integer   |not null, primary key        |
|email           |string    |not null, indexed, unique    |
|username        |string    |not null, indexed, unique    |
|password_digest |string    |not null                     |
|session_token   |datetime  |not null, indexed, unique    |
|created_at      |datetime  |not null                     |
|updated_at      |datetime  |not null                     |

* index on email, unique: true
* index on username, unique: true
* index on session_token, unique: true
* user has_many servers, channels, direct_messages, friends through memberships
* user has_many servers_owned through servers
* user has_many messages
* user has_many roles


## Servers
|column_name     |data_type |details                      |
|----------------|----------|-----------------------------|
|id              |integer   |not null, primary key        |
|name            |string    |not null, unique             |
|description     |string    |                             |
|is_private      |boolean   |inclusion: [true, false]     |
|owner_id        |integer   |not null, indexed            |
|created_at      |datetime  |not null                     |
|updated_at      |datetime  |not null                     |

* server has_many channels
* server has_many members through memberships
* server belongs_to owner (references user)


## Channels
|column_name     |data_type |details                      |
|----------------|----------|-----------------------------|
|id              |integer   |not null, primary key        |
|name            |string    |not null                     |
|is_voice        |boolean   |inclusion: [true, false]     |
|is_private      |boolean   |inclusion: [true, false]     |
|created_at      |datetime  |not null                     |
|updated_at      |datetime  |not null                     |

* channel belongs_to server
* channel has_many members through memberships
* channel has_many messages


## Direct Messages
|column_name     |data_type |details                      |
|----------------|----------|-----------------------------|
|id              |integer   |not null, primary key        |
|is_group        |boolean   |inclusion: [true, false]     |
|created_at      |datetime  |not null                     |
|updated_at      |datetime  |not null                     |

* direct_message has_many members through memberships
* direct_message has_many messages
* to DM someone, users must be part of the same server or friends
* to make group DMs, users can only add friends


## Messages (polymorphic association for channels/dms)
|column_name     |data_type |details                      |
|----------------|----------|-----------------------------|
|id              |integer   |not null, primary key        |
|text            |text      |not null                     |
|is_pinned       |boolean   |inclusion: [true, false]     |
|messageable_id  |integer   |not null, indexed            |
|messageable_type|string    |not null                     |
|author_id       |integer   |not null, indexed            |
|created_at      |datetime  |not null                     |
|updated_at      |datetime  |not null                     |

* index on [messageable_id, messageable_type], scope: { author_id }
* index on author_id
* message belongs_to author, channel || direct_message


## Memberships (joins table, polymorphic association for servers/channels/dms/users)
|column_name         |data_type |details                      |
|--------------------|----------|-----------------------------|
|id                  |integer   |not null, primary key        |
|member_id           |integer   |not null                     |
|membershipable_id   |integer   |not null                     |
|membershipable_type |string    |not null                     |
|created_at          |datetime  |not null                     |
|updated_at          |datetime  |not null                     |

* index on [membershipable_id, membershipable_type] scope: { member_id }, unique: true
* index on [membershipable_id, member_id], scope: { membershipable_type }, unique: true
* membership belongs_to member, server || channel || dm || friend

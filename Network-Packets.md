The packets in the list are extracted from logging functions from the 2015 Chinese client so it can be out of date or incomplete.

Client:
* CQ: client query
* CN: client notify
* CA: client acknowledge

Server:
* SQ: server query
* SN: server notify
* SA: server acknowledge

## Unsorted
### Client
| Name | Opcode | Info |
| ---- | ------ | ---- |
|  |  |  |
### Server
| Name | Opcode | Info |
| ---- | ------ | ---- |
|  |  |  |

## Login
### Client
| Name | Opcode | Info |
| ---- | ------ | ---- |
|  |  |  |
### Server
| Name | Opcode | Info |
| ---- | ------ | ---- |
|  |  |  |

## Match
### Client
| Name | Opcode | Info |
| ---- | ------ | ---- |
|  |  |  |
### Server
| Name | Opcode | Info |
| ---- | ------ | ---- |
|  |  |  |

## Chat
### Client
| Name | Opcode | Info |
| ---- | ------ | ---- |
| CN_COMMUNITY_CHAT |  |  |
| CQ_CHANNEL_CHAT |  |  |
| CQ_CHAT_CHANNEL_INVITE |  |  |
| CQ_WHISPER_SEND |  |  |
### Server
| Name | Opcode | Info |
| ---- | ------ | ---- |
| SN_COMMUNITY_CHAT |  |  |
| SN_TGCHAT_SERVER_INFO |  |  |
| SN_CHAT_CHANNEL_INVITE |  |  |
| SA_CHAT_CHANNEL_INVITE |  |  |
| SA_WHISPER_SEND |  |  |
| SN_WHISPER_RECEIVED |  |  |
| SA_CHANNEL_CHAT |  |  |
| SN_CHAT_CHANNEL_JOIN |  |  |
| SN_CHAT_CHANNEL_LEAVE |  |  |
| SN_CHAT_CHANNEL_MESSAGE |  |  |
| SN_CHAT_CHANNEL_USER_JOIN |  |  |
| SN_CHAT_CHANNEL_USER_LEAVE |  |  |

## Party
### Client
| Name | Opcode | Info |
| ---- | ------ | ---- |
| CQ_PARTY_CREATE |  |  |
| CQ_PARTY_MODIFY |  |  |
| CQ_PARTY_SWAP_TEAM |  |  |
| CQ_PARTY_INVITE |  |  |
| CQ_PARTY_INVITE_RECOMMEND |  |  |
| CQ_PARTY_INVITE_RECOMMEND_RESPONSE |  |  |
| CN_PARTY_INVITE_RESPONSE |  |  |
| CQ_PARTY_JOIN |  |  |
### Server
| Name | Opcode | Info |
| ---- | ------ | ---- |
| SA_PARTY_CREATE |  |  |
| SA_PARTY_INVITE |  |  |
| SN_PARTY_INVITE |  |  |
| SA_PARTY_INVITE_RECOMMEND |  |  |
| SN_PARTY_INVITE_RECOMMEND |  |  |
| SA_PARTY_INVITE_RECOMMEND_RESPONSE |  |  |
| SN_PARTY_INVITE_RECOMMEND_RESPONSE |  |  |
| SN_PARTY_JOIN |  |  |
| SA_PARTY_JOIN |  |  |
| SN_PARTY_LEAVE |  |  |
| SA_PARTY_LEAVE |  |  |
| SA_PARTY_ADD_BOT |  |  |
| SA_PARTY_REMOVE_BOT |  |  |
| SN_PARTY_CANCEL_INVITE |  |  |
| SA_SORTIE_ROOM_BREAKUP |  |  |
| SN_SORTIE_ROOM_BREAKUP |  |  |
| SQ_SORTIE_ROOM_FOUND |  |  |
| SN_SORTIE_ROOM_CONFIRM |  |  |
| SN_SORTIE_ROOM_GATHER_FINISH |  |  |
| SN_CHANNEL_CHATTING_CHANNEL |  |  |
| SN_READY_SORTIE_ROOM |  |  |
| SA_PARTY_SWAP_TEAM |  |  |
| SN_PARTY_SWAP_TEAM |  |  |
| SN_PARTY_INVITE_RESPONSE |  |  |
| SA_PARTY_BREAKUP |  |  |
| SN_PARTY_BREAKUP |  |  |
| SN_PARTY_KICKED |  |  |
| SA_PARTY_KICK_ALL |  |  |

## Friends
### Client
| Name | Opcode | Info |
| ---- | ------ | ---- |
| CQ_FRIEND_REQUEST |  |  |
| CQ_FRIEND_RESPOND |  |  |
| CQ_FRIEND_STATE_CHANGE |  |  |
| CQ_FRIEND_REQUEST_LEADER_INFO |  |  |
| CQ_FRIEND_SET_COMRADE |  |  |
| CQ_FRIEND_UNSET_COMRADE |  |  |
| CQ_FRIEND_REMOVE |  |  |
### Server
| Name | Opcode | Info |
| ---- | ------ | ---- |
| SN_FRIEND_LIST |  |  |
| SN_FRIEND_REQUEST_LIST |  |  |
| SN_FRIEND_LOGIN |  |  |
| SN_FRIEND_LOGOUT |  |  |
| SN_FRIEND_ADDED |  |  |
| SN_FRIEND_REMOVED |  |  |
| SA_FRIEND_REMOVE |  |  |
| SA_FRIEND_REQUEST |  |  |
| SN_FRIEND_REQUESTED |  |  |
| SA_FRIEND_RESPOND |  |  |
| SN_FRIEND_RESPONDED |  |  |
| SA_FRIEND_REQUEST_LEADER_INFO |  |  |
| SA_FRIEND_SET_COMRADE |  |  |
| SA_FRIEND_UNSET_COMRADE |  |  |
| SA_FRIEND_STATE_CHANGE |  |  |
| SN_FRIEND_STATE_CHANGED |  |  |
| SN_FRIEND_LEADER_CHANGED |  |  |

## Mail
### Client
| Name | Opcode | Info |
| ---- | ------ | ---- |
| CQ_MAIL_SHOW_LIST |  |  |
| CQ_MAIL_WRITE |  |  |
| CQ_MAIL_READ |  |  |
| CQ_MAIL_GET_ATTACHMENT |  |  |
| CQ_MAIL_MOVE |  |  |
### Server
| Name | Opcode | Info |
| ---- | ------ | ---- |
| SN_MAIL_UNREAD_NOTICE |  |  |
| SN_MAIL_LIST |  |  |
| SN_MAIL_BLOCKLIST |  |  |
| SN_MAIL_WRITE_RESULT |  |  |
| SN_MAIL_READ |  |  |
| SN_MAIL_GET_ATTACHMENT_RESULT |  |  |
| SN_MAIL_LIST_NEW_INBOX |  |  |
| SN_MAIL_MOVE_RESULT |  |  |

## Lobby/Matchmaking
### Client
| Name | Opcode | Info |
| ---- | ------ | ---- |
|  |  |  |
### Server
| Name | Opcode | Info |
| ---- | ------ | ---- |
|  |  |  |

## Item
### Client
| Name | Opcode | Info |
| ---- | ------ | ---- |
|  |  |  |
### Server
| Name | Opcode | Info |
| ---- | ------ | ---- |
|  |  |  |

## AI
### Client
| Name | Opcode | Info |
| ---- | ------ | ---- |
|  |  |  |
### Server
| Name | Opcode | Info |
| ---- | ------ | ---- |
|  |  |  |

## Legacy
### Client
| Name | Opcode | Info |
| ---- | ------ | ---- |
|  |  |  |
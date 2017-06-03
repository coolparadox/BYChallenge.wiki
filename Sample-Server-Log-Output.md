The following sample is of a server being accessed by the following clients:
- Client "1", odd type
- Client "2", event type

```
INFO:root:Byne challenge server instantiated.
INFO:root:binded to endpoint tcp://*:5555
DEBUG:root:received hello request from client 1
DEBUG:root:sent hello reply to client 1: protocol version 1, client value 0
DEBUG:root:received accept_value request from client 1: value 1
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 1: value 2
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 1: value 3
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 1: value 4
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 1: value 5
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received hello request from client 2
DEBUG:root:sent hello reply to client 2: protocol version 1, client value 0
DEBUG:root:received accept_value request from client 1: value 6
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 1
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 7
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 2
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 8
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 3
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received get_odd request from client 1
DEBUG:root:sent get_odd reply to client 1: value 47
DEBUG:root:received accept_value request from client 1: value 55
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 4
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 2
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 5
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 49
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 6
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 96
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received get_even request from client 2
DEBUG:root:sent get_even reply to client 2: value 62
DEBUG:root:received accept_value request from client 2: value 68
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 43
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 30
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 90
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 92
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 37
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 54
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 84
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received get_odd request from client 1
DEBUG:root:sent get_odd reply to client 1: value 95
DEBUG:root:received accept_value request from client 2: value 16
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 79
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 78
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 74
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received get_even request from client 2
DEBUG:root:sent get_even reply to client 2: value 88
DEBUG:root:received accept_value request from client 2: value 66
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 69
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 54
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 64
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 42
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 59
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 30
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 54
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 18
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 49
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 6
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 44
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received get_even request from client 2
DEBUG:root:sent get_even reply to client 2: value 54
DEBUG:root:received accept_value request from client 2: value 60
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received get_odd request from client 1
DEBUG:root:sent get_odd reply to client 1: value 31
DEBUG:root:received accept_value request from client 1: value 75
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 14
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 6
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 68
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 37
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 22
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 68
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 76
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 99
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 30
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 30
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 84
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 61
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 38
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 92
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 92
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 23
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 46
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received get_even request from client 2
DEBUG:root:sent get_even reply to client 2: value 70
DEBUG:root:received get_odd request from client 1
DEBUG:root:sent get_odd reply to client 1: value 21
DEBUG:root:received accept_value request from client 1: value 44
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 16
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 65
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 86
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 86
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 56
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 7
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 26
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 28
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 96
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 49
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 66
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 70
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 36
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 91
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 6
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 12
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received get_odd request from client 1
DEBUG:root:sent get_odd reply to client 1: value 55
DEBUG:root:received accept_value request from client 2: value 76
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 67
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 46
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received get_even request from client 2
DEBUG:root:sent get_even reply to client 2: value 42
DEBUG:root:received accept_value request from client 1: value 22
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 88
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 77
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 30
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 32
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 72
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 87
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 14
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 42
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 56
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 97
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received get_odd request from client 1
DEBUG:root:sent get_odd reply to client 1: value 75
DEBUG:root:received accept_value request from client 2: value 98
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 72
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 40
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 47
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 82
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 22
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received get_even request from client 2
DEBUG:root:sent get_even reply to client 2: value 60
DEBUG:root:received accept_value request from client 2: value 42
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 97
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 2
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 72
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 62
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 47
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 22
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 22
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 82
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 97
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 42
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 72
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 2
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 47
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received get_even request from client 2
DEBUG:root:sent get_even reply to client 2: value 88
DEBUG:root:received get_odd request from client 1
DEBUG:root:sent get_odd reply to client 1: value 5
DEBUG:root:received accept_value request from client 2: value 90
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 52
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 78
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 57
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 66
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 62
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 54
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 67
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 42
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 72
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 30
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 77
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 18
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 82
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 6
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 87
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received get_even request from client 2
DEBUG:root:sent get_even reply to client 2: value 4
DEBUG:root:received accept_value request from client 2: value 10
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 92
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received get_odd request from client 1
DEBUG:root:sent get_odd reply to client 1: value 17
DEBUG:root:received accept_value request from client 2: value 14
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 9
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 18
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 26
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 22
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 43
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 26
DEBUG:root:sent accept_value reply to client 2
DEBUG:root:received accept_value request from client 1: value 60
DEBUG:root:sent accept_value reply to client 1
DEBUG:root:received accept_value request from client 2: value 30
DEBUG:root:sent accept_value reply to client 2
```
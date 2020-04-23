Below is an example config and what each line means
```
multiverse:                           <--- Don't touch
  world:                              <--- The name of the world to apply settings to
    censor-list: <list ID>            <--- ID of the censor list to use for the world
  world2:                             <--- The name of the next world to apply settings to

chat-moderation:                      <--- Don't touch
  censor-list:                        <--- Don't touch
    example:                          <--- The ID of this censor list
      - badword                       <--- Word to censor out. Each line is an entry
      - reallybadword                 <--- Another word to censor out.

world-groups:                         <--- Don't touch
  example:                            <--- Group Name/ID can really be anything
    - world                           <--- Name of world to put into this group
    - world2                          <--- Name of world to put into this group
  group2:                             <--- Group Name/ID can really be anything
    - world                           <--- Name of world to put into this group
    - another_world                   <--- Name of world to put into this group
    - bestWorld                       <--- Name of world to put into this group
```
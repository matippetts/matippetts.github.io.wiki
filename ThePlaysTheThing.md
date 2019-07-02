# The Play's the Thing

## Plays

A play is a metaphor for process management. Plays have characters, acts, and scenes, which take place at locations.

```plantuml
@startuml
skinparam backgroundColor Grey

class Scene <<Conversation>>

class Character
Character o-- Role : parts

Play *-- Act : acts

Act *-- Scene : > scenes

Scene -left- Place : > setting

Scene *-- Line : > lines

Line -o Role : speaker

@enduml
```

## Productions

Productions of plays are staged at a venue. A production is a run of scheduled rehersals and performances. Productions have crew, who build sets and change them between scenes.

## Performances


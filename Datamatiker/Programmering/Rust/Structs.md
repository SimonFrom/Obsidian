#### Typer af structs:

## Struct
Den almindelige type af en struct. Her er felterne navngivet, 
som man ville gøre med en C# klasse.

```rust
struct User {
	active: bool,
	username: string,
	email: string,
}
```

For at kunne bruge en **struct** laver man en instans med af den med specifikke værdier
```rust
let mut user1 = User {
	active: true,
	username: String::from("AgoodUsername"),
	email: String::from("enEmail@mail.com"),
};
``` 

I eksemplet over er **user1** oprettet muterbar som tillader at værdierne kan ændres:
```rust
user1.email = String::from("enNyEmail@mail.com")
```

En **struct** kan også indgå i en metode. Her vist, hvor retur typen er **User**:
```rust
fn buildUser(email: String, username: String) -> User {
	User {
		active: true, 
		username: username,
		email: email,
	}
}
```

At skulle tildele alle felter en værdi, *username: username*, kan hurtigt blive langt.
Derfor er der snydekode med *Field Init Shorthand*:
```rust
fn buildUser(email: String, username: String) -> User {
	User {
		active: true, 
		username,
		email,
	}
}
```
Så længe at input variablerne er navngivet ens med felterne, kan man undlade at tildele værdien direkte.
## Tuple Struct
Det er også muligt at angive en **struct** kun med datatyper uden navne:
```rust
struct Color(i32, i32, i32)
struct Point(i32, i32, i32)
```
Denne minder mere om en tuple fra C# eller et array. 
Det er vigtigt at huske at selvom den eneste forskel på de to eksempler er navnet,
så vil de i rust være to forskellige type ved et tjek. 
Altså kan en metode der kræver Color, ikke tage imod et Point, på trods af at signaturen er ens.


## Unit Struct
Disse kan sammenlignes med anonyme metoder, som bare bliver navngivet og defineret et andet sted.
```rust
struct AlwaysEqual:
```
Semikolon er vigtigt som afslutning.
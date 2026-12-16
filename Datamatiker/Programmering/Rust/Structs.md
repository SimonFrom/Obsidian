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

## Unit Struct

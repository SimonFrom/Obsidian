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

I eksemplet over er user1 oprettet muterbar som tillader at værdierne kan ændres:

```rust
user1.email = String::from("enNyEmail@mail.com")
```



## Tuple Struct

## Unit Struct

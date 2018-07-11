# Our set of refreshing answer and questions, to help me make my knowledge about c# up to date.

## Explain keyword in sealed class in C#?
### Wyjaśnij znaczenie sealed w C#?

> * sprawaia, że po klasie nie można dziedziczyć
> * sprawia, że metoda nie może zostać przesłonięta. Każda metoda z domysłu jest **sealed**. Jeżeli mamy metodę wirtualną (**virtual**) i chcemy, żeby przestała być **virtual** po którymś override, to robimy **sealed override**, dzięki czemu nie może ona być dalej przesłaniana.


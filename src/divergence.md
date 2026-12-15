r[divergence]
# Divergence

r[divergence.intro]
A *diverging expression* is an expression that never completes normal execution.

```rust
fn diverges() -> ! {
    panic!("This function never returns!");
}

fn example() {
    let x: i32 = diverges(); // This line never completes.
    println!("This is never printed: {x}");
}
```

See the following rules for specific divergence behavior:

- [asm.diverging.naked_asm] --- `naked_asm!`.
- [asm.diverging.noreturn] --- `noreturn` in `asm!`.
- [asm.diverging.operands] --- Operands of `asm!`.
- [expr.arith-logic.diverging] --- Arithmetic and logical expressions.
- [expr.array.diverging] --- Array expressions.
- [expr.array.index.diverging] --- Index expressions.
- [expr.as.diverging] --- `as` expressions.
- [expr.assign.diverging] --- Assignment expressions.
- [expr.await.diverging] --- `.await` expressions.
- [expr.block.async.diverging] --- Async block expressions.
- [expr.block.diverging] --- Block expressions.
- [expr.bool-logic.diverging] --- Lazy boolean expressions.
- [expr.borrow.diverging] --- Borrow expressions.
- [expr.call.diverging] --- Call expressions.
- [expr.closure.diverging] --- Closure expressions.
- [expr.cmp.diverging] --- Comparison expressions.
- [expr.compound-assign.diverging] --- Compound assignment expressions.
- [expr.deref.diverging] --- Dereference expressions.
- [expr.field.diverging] --- Field expressions.
- [expr.if.chains.diverging] --- `if` condition chains.
- [expr.if.diverging] --- `if` expressions.
- [expr.if.let.diverging] --- `if let` conditions.
- [expr.literal.diverging] --- Literal expressions.
- [expr.loop.block-labels.type] --- Labeled block expressions with `break`.
- [expr.loop.break-value.diverging] --- `loop` expressions with `break`.
- [expr.loop.break.diverging] --- `break` expressions.
- [expr.loop.continue.diverging] --- `continue` expressions.
- [expr.loop.for.diverging] --- `for` loop expressions.
- [expr.loop.infinite.diverging] --- Infinite `loop` expressions.
- [expr.loop.while.diverging] --- `while` loop expressions.
- [expr.match.arms.diverging] --- Arms of `match` expressions.
- [expr.match.empty] --- Empty `match` expressions.
- [expr.match.scrutinee.diverging] --- Scrutinees of `match` expressions.
- [expr.method.diverging] --- Method call expressions.
- [expr.negate.diverging] --- Negation expressions.
- [expr.paren.diverging] --- Parenthesized expressions.
- [expr.path.diverging] --- Path expressions.
- [expr.placeholder.diverging] --- Underscore expressions.
- [expr.range.diverging] --- Range expressions.
- [expr.return.diverging] --- `return` expressions.
- [expr.struct.diverging] --- Struct expressions.
- [expr.try.diverging] --- Try propagation expressions.
- [expr.tuple-index.diverging] --- Tuple indexing expressions.
- [expr.tuple.diverging] --- Tuple expressions.
- [statement.let.diverging] --- `let` statements.

> [!NOTE]
> The [`panic!`] macro and related panic-generating macros like [`unreachable!`] also have the type [`!`] and are diverging.

r[divergence.never-value]
[Value expressions] of type [`!`] are diverging expressions.

```rust
fn f() -> ! { let _: ! = loop {}; } // OK.
//                       ^^^^^^^ Diverging value expression.
```

r[divergence.never-place]
[Place expressions] of type [`!`] that are [read][divergence.place-read] are diverging expressions.

```rust
fn f(x: !) -> ! { let _x = x; }
//                         ^
//     Reading this place expression of type `!` makes it diverge.
```

```rust,compile_fail,E0308
fn f(x: !) -> ! { let _: ! = x; } // ERROR: Mismatched types.
//                           ^
//     This place expression is not read and does not diverge.
```

> [!NOTE]
> Other expressions, including expressions of other types, may also be diverging expressions when they contain diverging expressions.
>
> ```rust
> fn f1() -> ! { let _: Option<!> = Some(loop {}); } // OK.
> //                                ^^^^^^^^^^^^^
> //     This value expression diverges despite not being of type `!`.
> fn f2() -> ! { let _: &! = &*&loop {}; } // OK.
> //                          ^^^^^^^^^
> //     This place expression is not read but diverges anyway.
> fn f3() -> ! { *{loop {}; &mut 0u8} = 0u8; } // OK.
> //             ^^^^^^^^^^^^^^^^^^^^
> //      This assignee expression is diverging.
> ```

> [!NOTE]
> Though `!` is considered an uninhabited type, a type being uninhabited is not sufficient for it to diverge.
>
> ```rust,compile_fail,E0308
> enum Empty {}
> fn make_never() -> ! {loop{}}
> fn make_empty() -> Empty {loop{}}
>
> fn diverging() -> ! {
>     // This has a type of `!`.
>     // So, the entire function is considered diverging.
>     make_never();
>     // OK: The type of the body is `!` which matches the return type.
> }
> fn not_diverging() -> ! {
>     // This type is uninhabited.
>     // However, the entire function is not considered diverging.
>     make_empty();
>     // ERROR: The type of the body is `()` but expected type `!`.
> }
> ```

> [!NOTE]
> Divergence can propagate to the surrounding block. See [expr.block.diverging].

r[divergence.place-read]
## Place expression reads for never types

r[divergence.place-read.intro]
When a [place expression] is used in a context that calls for a value, the place expression is *read*. But certain situations take the place itself without reading its value. In these situations, a place expression of the [never type] does not diverge only due to its type.

```rust,compile_fail,E0308
fn f(x: !) -> ! {
    let _: &! = &x;
} // ERROR: Mismatched types.
```

```rust
fn f() -> ! {
    let _: &! = &*&loop {};
} // OK.
```

r[divergence.place-read.value-expressions]
A [value expression] always constitutes a read for divergence calculation.

r[divergence.place-read.not-read]
A place expression constitutes a read for divergence calculation **except** for the following situations:

- As the operand of a [borrow expression].
- As the scrutinee of a [`match` expression], when not every arm's pattern constitutes a read (see [divergence.place-read.patterns]).
- As the [scrutinee] of a [`let` condition], when the pattern does not constitute a read.
- As the initializer of a [`let` statement], when the pattern does not constitute a read.

> [!EXAMPLE]
> The following compile-fail examples are structured around [the behavior of block divergence][expr.block.diverging]. Each function returns `!`. Examples that contain a diverging place expression that is **not** read from cause the final type of the body to be `()`, which fails to type check. If the diverging place expression is read from, then every code path is diverging, and the type of the body would be `!` and it would compile successfully.
>
> ```rust,compile_fail,E0308
> fn borrow_operand_not_read(x: !) -> ! {
>     &x;
>     // ERROR: expected `!`, found `()`
> }
> ```
>
> ```rust,compile_fail,E0308
> fn match_scrutinee_not_read_with_non_reading_patterns(x: !) -> ! {
>     match x {
>         _ => {}
>     };
>     // ERROR: expected `!`, found `()`
> }
> ```
>
> In contrast, when an arm uses a binding pattern (which constitutes a read), the scrutinee `x: !` is read, and reading an uninhabited place diverges. Note that the match is a statement here, just like the non-reading example above. The difference is that this statement is now considered diverging, so the block has the never type because the block diverges and [does not have a final expression][expr.block.value-diverges-no-trailing-expr]:
>
> ```rust
> fn match_scrutinee_read_with_reading_patterns(x: !) -> ! {
>     match x {
>         a => {}
>     }; // OK: this statement diverges
> }
> ```

r[divergence.place-read.patterns]
A pattern *constitutes a read* of the value it is matched against in all cases except as follows:

- The [wildcard pattern] `_` does not constitute a read.
- An [or-pattern] `p1 | p2 | ...` constitutes a read only if *all* of its alternatives constitute a read.

```rust
fn pattern_is_read(x: !) -> ! {
    // OK: Pattern is read, so the match expression diverges.
    match x {
        a => {}
    };
}
```

```rust,compile_fail,E0308
fn wildcard_pattern_not_read(x: !) -> ! {
    match x {
        _ => {}
    };
    // ERROR: expected `!`, found `()`
}
```

```rust
fn or_pattern_read_in_all_patterns(x: !) -> ! {
    // OK: This statement is diverging.
    let (a | a) = x;
}
```

```rust,compile_fail,E0308
fn or_pattern_not_read_if_any_alternative_is_non_reading(x: !) -> ! {
    let (_ | _) = x;
    // ERROR: expected `!`, found `()`
}
```

r[divergence.fallback]
## Fallback

If a type to be inferred is only unified with diverging expressions, then that type will be inferred to be [`!`].

> [!EXAMPLE]
> ```rust,compile_fail,E0277
> fn foo() -> i32 { 22 }
> match foo() {
>     // ERROR: The trait bound `!: Default` is not satisfied.
>     4 => Default::default(),
>     _ => return,
> };
> ```

> [!NOTE]
> Importantly, type unification may happen *structurally*, so the fallback `!` may be part of a larger type. The following compiles:
>
> ```rust
> fn foo() -> i32 { 22 }
> // This has the type `Option<!>`, not `!`
> match foo() {
>     4 => Default::default(),
>     _ => Some(return),
> };
> ```

<!-- TODO: This last point should likely should be moved to a more general "type inference" section discussing generalization + unification. -->

[`!`]: type.never
[borrow expression]: expr.operator.borrow
[`let` condition]: expr.if.let
[`let` statement]: statement.let
[`match` expression]: expr.match
[never type]: type.never
[or-pattern]: patterns.or
[place expression]: expr.place-value.place-memory-location
[place expressions]: expr.place-value.place-memory-location
[scrutinee]: glossary.md#scrutinee
[value expression]: expr.place-value.value-result
[value expressions]: expr.place-value.value-result
[wildcard pattern]: patterns.wildcard.intro

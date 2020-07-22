# Checker

## План написания программы

1. Написать библиотеку для заполнения стэка.
2. Валидация и заполнение стэка поступающими аргументами.
3. Валидация и заполнение массива команд.
4. Добавить функций в библиотеку для операций со стеком.
5. Исполнение команд.
6. Проверка на отсортированность стэка.

## Libstackint

```
typedef struct	s_stack_int
{
	t_bool		empty;
	size_t		size;
	t_list_int	*stack;
}				t_stack_int;
```

```
typedef struct	s_list_int
{
	int			value;
	t_list_int	*next;
}				t_list_int;
```

```
typedef struct	s_list_int
{
	int			value;
	t_list_int	*next;
}				t_list_int;
```

```
typedef enum
{
				false,
				true
}				t_bool;
```


Add element to the top of stack, flag `check_duplicate` checks for duplicate in stack, if there is duplicate, returns `False`.
```
t_bool	stack_int_push(t_stack_int *stack, int value, t_bool check_duplicate);
```
Delete element from the top of stack, if stack is empty, returns `False`.
```
t_bool	stack_int_pop(t_stack_int *stack);
```
Swaps two top elements in stack, if there is fewer than 2 elements, returns `False`.
```
t_bool	stack_int_swap_first_elems(t_stack_int *stack);
```
Pop top element from `stack_b` and push it to `stack_a`, if `stack_b` has fewer than 2 elements, returns `False`.
```
t_bool	stack_int_push_to_other(t_stack_int *stack_a, t_stack_int *stack_b);
```
The top element of the stack is placed at the very bottom, if there is fewer than 2 elements, returns `False`.
```
t_bool	stack_int_rotate(t_stack_int *stack);
```
The lowest element is placed at the very top, if there is fewer than 2 elements, returns `False`.
```
t_bool	stack_int_reverse_rotate(t_stack_int *stack);
```

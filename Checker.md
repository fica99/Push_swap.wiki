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

```
t_bool	stack_int_push(t_stack_int *stack, int value);
t_bool	stack_int_pop(t_stack_int *stack);
```

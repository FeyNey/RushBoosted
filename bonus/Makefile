# **************************************************************************** #
#                                                                              #
#                                                         :::      ::::::::    #
#    Makefile                                           :+:      :+:    :+:    #
#                                                     +:+ +:+         +:+      #
#    By: acoste <acoste@student.42perpignan.fr>     +#+  +:+       +#+         #
#                                                 +#+#+#+#+#+   +#+            #
#    Created: 2025/09/20 18:20:06 by acoste            #+#    #+#              #
#    Updated: 2025/09/20 21:27:11 by acoste           ###   ########.fr        #
#                                                                              #
# **************************************************************************** #

NAME = Rush00

CC = cc

CFLAGS = -Wall -Wextra -Werror

SRCS_DIR = srcs
OBJS_DIR = .objs

LIST_SRCS = main.c

LIST_OBJS = $(LIST_SRCS:.c=.o)

OBJS = $(addprefix $(OBJS_DIR)/, $(LIST_OBJS))

all : $(NAME)

$(NAME) : $(OBJS)
	$(CC) $(CFLAGS) $(OBJS) -o $(NAME)

$(OBJS_DIR)/%.o: $(SRCS_DIR)/%.c
	@mkdir -p $(OBJS_DIR)
	$(CC) $(CFLAGS) -o $@ -c $<

clean :
	rm -rf $(OBJS_DIR)

fclean : clean
	rm -rf $(NAME)

re : fclean all

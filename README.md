# 18

#ifndef GAME_H
#define GAME_H

#define MAX_GAMES 50

typedef struct {
	char name[50];
	int game_id;
	int pub_id;
	int min_age;
	int players;
	int duration;
} BoardGame;

void input_games(BoardGame arr[], int n);
void print_filtered(const BoardGame arr[], int n);
int write_games_file(const char* fname, const BoardGame arr[], int n);
int read_and_calc_file(const char* fname);

#endif


#define _CRT_SECURE_NO_DEPRECATE
#include <stdio.h>
#include "game.h"

void input_games(BoardGame arr[], int n) {
	for (int i = 0; i < n; i++) {
		printf("\nИгра #%d\n", i + 1);
		printf("Название (без пробелов, например Domik_v_lesu): ");
		scanf("%49s", arr[i].name);

		printf("Код игры: ");
		scanf("%d", &arr[i].game_id);

		printf("Код издателя: ");
		scanf("%d", &arr[i].pub_id);

		printf("Минимальный возраст игроков: ");
		scanf("%d", &arr[i].min_age);

		printf("Количество игроков: ");
		scanf("%d", &arr[i].players);

		printf("Средняя продолжительность партии (мин): ");
		scanf("%d", &arr[i].duration);
	}
}

void print_filtered(const BoardGame arr[], int n) {
	int found = 0;

	printf("\nИгры для 3-5 игроков с длительностью до 90 минут:\n");
	printf("-------------------------------------------------------------\n");

	for (int i = 0; i < n; i++) {
		if (arr[i].players >= 3 && arr[i].players <= 5 && arr[i].duration <= 90) {
			printf("Название: %s | Код игры: %d | Издатель: %d | Возраст: %d+ | Игроков: %d | Время: %d мин\n",
				arr[i].name,
				arr[i].game_id,
				arr[i].pub_id,
				arr[i].min_age,
				arr[i].players,
				arr[i].duration);
			found = 1;
		}
	}

	if (!found) {
		printf("Подходящих игр не найдено.\n");
	}
}


#define _CRT_SECURE_NO_DEPRECATE
#include <stdio.h>
#include "game.h"

int write_games_file(const char* fname, const BoardGame arr[], int n) {
	FILE* out;

	puts("\nОткрытие файла для записи...");
	if ((out = fopen(fname, "w")) == NULL) {
		printf("Ошибка открытия файла для записи.\n");
		return -1;
	}

	for (int i = 0; i < n; i++) {
		fprintf(out, "%s %d %d %d %d %d\n",
			arr[i].name,
			arr[i].game_id,
			arr[i].pub_id,
			arr[i].min_age,
			arr[i].players,
			arr[i].duration);
	}

	fclose(out);
	printf("Данные записаны в файл %s.\n", fname);
	return 0;
}

int read_and_calc_file(const char* fname) {
	FILE* in;
	BoardGame g;
	int total_count = 0;
	int match_count = 0;
	int sum_duration = 0;

	puts("\nОткрытие файла для чтения...");
	if ((in = fopen(fname, "rt")) == NULL) {
		printf("Ошибка открытия файла для чтения.\n");
		return -1;
	}

	printf("\nЗаписи из файла по условию (3-5 игроков, до 90 мин):\n");
	printf("-------------------------------------------------------------\n");

	while (fscanf(in, "%49s %d %d %d %d %d",
		g.name,
		&g.game_id,
		&g.pub_id,
		&g.min_age,
		&g.players,
		&g.duration) == 6) {

		total_count++;

		if (g.players >= 3 && g.players <= 5 && g.duration <= 90) {
			printf("%s (код %d, изд. %d, %d+, игроков: %d, %d мин)\n",
				g.name,
				g.game_id,
				g.pub_id,
				g.min_age,
				g.players,
				g.duration);

			match_count++;
			sum_duration += g.duration;
		}
	}

	fclose(in);

	printf("\n--- Итоги (ДЗ) ---\n");
	printf("Всего записей в файле: %d\n", total_count);
	printf("Подходящих игр: %d\n", match_count);

	if (match_count > 0) {
		double avg_time = (double)sum_duration / match_count;
		printf("Средняя продолжительность партии подходящих игр: %.1lf мин\n", avg_time);
	}
	else {
		printf("Среднюю продолжительность вычислить нельзя (подходящих игр нет).\n");
	}

	return 0;
}







#define _CRT_SECURE_NO_DEPRECATE
#include <stdio.h>
#include <locale.h>
#include "game.h"

int main() {
	char fname[30] = "games.txt";
	BoardGame games[MAX_GAMES];
	int n = 0;
	int choice;

	setlocale(LC_CTYPE, ".utf-8");

	do {
		printf("\n=== Меню (Вариант 14: Настольная игра) ===\n");
		printf("1 - Ввести игры и записать в файл\n");
		printf("2 - Прочитать файл и выполнить расчёт (ДЗ)\n");
		printf("0 - Выход\n");
		printf("Выбор: ");
		scanf("%d", &choice);

		if (choice == 1) {
			printf("Введите количество игр (1..%d): ", MAX_GAMES);
			scanf("%d", &n);

			if (n > 0 && n <= MAX_GAMES) {
				input_games(games, n);
				print_filtered(games, n);
				write_games_file(fname, games, n);
			}
			else {
				printf("Некорректное количество.\n");
			}
		}
		else if (choice == 2) {
			read_and_calc_file(fname);
		}
		else if (choice != 0) {
			printf("Неверный пункт меню.\n");
		}
	} while (choice != 0);

	return 0;
}



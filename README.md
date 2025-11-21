# freefire
free fire

/*
 * island.c
 * Mini-game: sobrevivência em ilha hostil
 *
 * Compilar:
 *   gcc -std=c11 -O2 -Wall -Wextra -o island island.c
 *
 * Executar:
 *   ./island
 *
 * Recursos:
 * - Inventory com array dinâmico (sequencial) e lista encadeada
 * - Selection Sort (ordenar por name/type/priority)
 * - Binary Search (em array ordenado por name)
 * - Linear search em lista encadeada
 * - Contadores de operações para comparar estruturas
 * - "Construção da torre" como objetivo de fuga
 *
 * Objetivo: coletar recursos, preparar e fugir.
 */

#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>
#include <ctype.h>

/* ---------- Tipos e constantes ---------- */

#define INITIAL_CAPACITY 8
#define MAX_NAME_LEN 64

typedef enum { FOOD = 0, TOOL = 1, WEAPON = 2 } ItemType;

const char *ItemTypeName[] = { "FOOD", "TOOL", "WEAPON" };

/* Item */
typedef struct {
    char name[MAX_NAME_LEN];
    ItemType type;
    int priority; /* maior = mais importante/útil */
} Item;

/* Inventário sequencial (array dinâmico) */
typedef struct {
    Item *items;
    int size;
    int capacity;
    unsigned long ops; /* contador de operações para comparação (comparações/assignments) */
} InventoryArray;

/* Lista encadeada alternativa */
typedef struct Node {
    Item item;
    struct Node *next;
} Node;

typedef struct {
    Node *head;
    int size;
    unsigned long ops; /* contador de operações (itens percorridos, comparações) */
} InventoryList;

/* ---------- Protótipos (array) ---------- */

InventoryArray *inv_create(void);
void inv_free(InventoryArray *inv);
void inv_add(InventoryArray *inv, Item it);
int inv_remove_by_name(InventoryArray *inv, const char *name); /* retorna 1 se removido */
void inv_print(const InventoryArray *inv);
void inv_selection_sort(InventoryArray *inv, int key); /* key: 0=name,1=type,2=priority */
int inv_binary_search_by_name(const InventoryArray *inv, const char *name); /* -1 se não achar */

/* ---------- Protótipos (lista) ---------- */

InventoryList *list_create(void);
void list_free(InventoryList *list);
void list_add(InventoryList *list, Item it);
int list_remove_by_name(InventoryList *list, const char *name);
void list_print(const InventoryList *list);
int list_linear_search_by_name(InventoryList *list, const char *name); /* 1 se encontrado */

/* ---------- Utilitários / Jogo ---------- */

Item make_item(const char *name, ItemType t, int priority);
void scavenge_random(InventoryArray *inv);
void to_lower_inplace(char *s);
void build_escape_tower(InventoryArray *inv);
int check_requirements_for_tower(InventoryArray *inv);
void compare_searches(InventoryArray *inv, InventoryList *list);
void demo_fill(InventoryArray *inv);

/* ---------- Implementação (array) ---------- */

InventoryArray *inv_create(void) {
    InventoryArray *inv = malloc(sizeof(InventoryArray));
    if (!inv) { perror("malloc"); exit(EXIT_FAILURE); }
    inv->capacity = INITIAL_CAPACITY;
    inv->size = 0;
    inv->items = malloc(sizeof(Item) * inv->capacity);
    if (!inv->items) { perror("malloc"); exit(EXIT_FAILURE); }
    inv->ops = 0;
    return inv;
}

void inv_free(InventoryArray *inv) {
    if (!inv) return;
    free(inv->items);
    free(inv);
}

void inv_resize_if_needed(InventoryArray *inv) {
    if (inv->size >= inv->capacity) {
        int newcap = inv->capacity * 2;
        Item *tmp = realloc(inv->items, sizeof(Item) * newcap);
        if (!tmp) { perror("realloc"); exit(EXIT_FAILURE); }
        inv->items = tmp;
        inv->capacity = newcap;
    }
}

void inv_add(InventoryArray *inv, Item it) {
    inv_resize_if_needed(inv);
    inv->items[inv->size++] = it;
    inv->ops += 1; /* one assignment */
}

/* remove o primeiro item com nome igual (case-insensitive) */
int inv_remove_by_name(InventoryArray *inv, const char *name) {
    for (int i = 0; i < inv->size; ++i) {
        inv->ops += 1; /* comparison */
        if (strcasecmp(inv->items[i].name, name) == 0) {
            /* shift left */
            for (int j = i; j < inv->size - 1; ++j) {
                inv->items[j] = inv->items[j+1];
                inv->ops += 1; /* assignment */
            }
            inv->size--;
            return 1;
        }
    }
    return 0;
}

void inv_print(const InventoryArray *inv) {
    printf("Inventory (array) - size=%d capacity=%d\n", inv->size, inv->capacity);
    if (inv->size == 0) { printf("  (vazio)\n"); return; }
    for (int i = 0; i < inv->size; ++i) {
        printf("  [%2d] %-20s | %-6s | prio=%d\n",
               i, inv->items[i].name, ItemTypeName[inv->items[i].type], inv->items[i].priority);
    }
}

/* comparator helpers */
static int cmp_name(const Item *a, const Item *b) {
    return strcasecmp(a->name, b->name);
}
static int cmp_type(const Item *a, const Item *b) {
    if (a->type < b->type) return -1;
    if (a->type > b->type) return 1;
    return 0;
}
static int cmp_priority(const Item *a, const Item *b) {
    return (a->priority < b->priority) ? -1 : ((a->priority > b->priority) ? 1 : 0);
}

/* Selection sort (stable not guaranteed) by key */
void inv_selection_sort(InventoryArray *inv, int key) {
    /* key: 0=name,1=type,2=priority */
    for (int i = 0; i < inv->size - 1; ++i) {
        int minidx = i;
        for (int j = i + 1; j < inv->size; ++j) {
            inv->ops += 1; /* comparison */
            int cmp = 0;
            if (key == 0) cmp = cmp_name(&inv->items[j], &inv->items[minidx]);
            else if (key == 1) cmp = cmp_type(&inv->items[j], &inv->items[minidx]);
            else cmp = cmp_priority(&inv->items[j], &inv->items[minidx]);
            if (cmp < 0) minidx = j;
        }
        if (minidx != i) {
            Item tmp = inv->items[i];
            inv->items[i] = inv->items[minidx];
            inv->items[minidx] = tmp;
            inv->ops += 3; /* rough: 3 assignments for swap */
        }
    }
}

/* Binary search by name in array sorted by name. Returns index or -1 */
int inv_binary_search_by_name(const InventoryArray *inv, const char *name) {
    int lo = 0, hi = inv->size - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        int cmp = strcasecmp(inv->items[mid].name, name);
        /* We won't count ops here; caller can inspect inv->ops before/after if desired */
        if (cmp == 0) return mid;
        else if (cmp < 0) lo = mid + 1;
        else hi = mid - 1;
    }
    return -1;
}

/* ---------- Implementação (lista) ---------- */

InventoryList *list_create(void) {
    InventoryList *l = malloc(sizeof(InventoryList));
    if (!l) { perror("malloc"); exit(EXIT_FAILURE); }
    l->head = NULL;
    l->size = 0;
    l->ops = 0;
    return l;
}

void list_free(InventoryList *list) {
    if (!list) return;
    Node *cur = list->head;
    while (cur) {
        Node *nx = cur->next;
        free(cur);
        cur = nx;
    }
    free(list);
}

void list_add(InventoryList *list, Item it) {
    Node *n = malloc(sizeof(Node));
    if (!n) { perror("malloc"); exit(EXIT_FAILURE); }
    n->item = it;
    n->next = list->head;
    list->head = n;
    list->size++;
    list->ops += 1; /* one pointer assignment counted */
}

/* removes first occurrence by name (case-insensitive) */
int list_remove_by_name(InventoryList *list, const char *name) {
    Node *cur = list->head;
    Node *prev = NULL;
    while (cur) {
        list->ops += 1; /* comparison */
        if (strcasecmp(cur->item.name, name) == 0) {
            if (prev) prev->next = cur->next;
            else list->head = cur->next;
            free(cur);
            list->size--;
            return 1;
        }
        prev = cur;
        cur = cur->next;
    }
    return 0;
}

void list_print(const InventoryList *list) {
    printf("Inventory (list) - size=%d\n", list->size);
    if (!list->head) { printf("  (vazio)\n"); return; }
    Node *cur = list->head;
    int idx = 0;
    while (cur) {
        printf("  [%2d] %-20s | %-6s | prio=%d\n",
               idx, cur->item.name, ItemTypeName[cur->item.type], cur->item.priority);
        cur = cur->next; idx++;
    }
}

/* linear search by name (case-insensitive). Returns 1 if found */
int list_linear_search_by_name(InventoryList *list, const char *name) {
    Node *cur = list->head;
    while (cur) {
        list->ops += 1; /* comparison */
        if (strcasecmp(cur->item.name, name) == 0) return 1;
        cur = cur->next;
    }
    return 0;
}

/* ---------- Utilitários / Gameplay ---------- */

Item make_item(const char *name, ItemType t, int priority) {
    Item it;
    strncpy(it.name, name, MAX_NAME_LEN-1);
    it.name[MAX_NAME_LEN-1] = '\0';
    it.type = t;
    it.priority = priority;
    return it;
}

/* Random scavenge yields an item from a small pool */
void scavenge_random(InventoryArray *inv) {
    const char *pool_names[] = {
        "apple", "canned_food", "water_bottle", "stick", "rope", "wood_plank",
        "knife", "axe", "bandage", "metal_scrap", "flare", "hammer"
    };
    const ItemType pool_types[] = {
        FOOD, FOOD, FOOD, TOOL, TOOL, TOOL, WEAPON, WEAPON, TOOL, TOOL, TOOL, TOOL
    };
    const int pool_prio[] = {3,5,4,2,6,5,7,9,4,3,8,6};
    int pool_n = sizeof(pool_names)/sizeof(pool_names[0]);
    int idx = rand() % pool_n;
    Item it = make_item(pool_names[idx], pool_types[idx], pool_prio[idx]);
    inv_add(inv, it);
    printf("Você encontrou: %s (%s, prio=%d)\n", it.name, ItemTypeName[it.type], it.priority);
}

/* lower-case in-place for user input comparisions */
void to_lower_inplace(char *s) {
    for ( ; *s; ++s) *s = (char)tolower((unsigned char)*s);
}

/* Tower requirements:
   We'll require: at least 3 wood-related tools/items (wood_plank, rope, stick or any TOOL with priority >=5),
   plus at least 2 food items, plus a WEAPON with priority>=7 (for last-minute defense).
   These are arbitrary but integrate inventory checks.
*/
int check_requirements_for_tower(InventoryArray *inv) {
    int wood_tools = 0;
    int food_count = 0;
    int strong_weapon = 0;
    for (int i = 0; i < inv->size; ++i) {
        Item *it = &inv->items[i];
        if (it->type == TOOL && it->priority >= 5) wood_tools++;
        if (it->type == FOOD) food_count++;
        if (it->type == WEAPON && it->priority >= 7) strong_weapon++;
    }
    return (wood_tools >= 3 && food_count >= 2 && strong_weapon >= 1);
}

void build_escape_tower(InventoryArray *inv) {
    if (check_requirements_for_tower(inv)) {
        printf("\nVocê tem os recursos necessários para construir a torre de fuga!\n");
        printf("Construindo torre... (consome: 3 ferramentas/wood, 2 alimentos, 1 arma forte)\n");
        /* Consumir itens: remove first matches matching criteria */
        int consumed_wood = 0, consumed_food = 0, consumed_weapon = 0;
        /* We'll remove by scanning and marking by name to remove later to avoid messing indices mid-loop */
        char to_remove[inv->size][MAX_NAME_LEN];
        int rem_count = 0;
        for (int i = 0; i < inv->size && (consumed_wood<3 || consumed_food<2 || consumed_weapon<1); ++i) {
            Item *it = &inv->items[i];
            if (consumed_wood < 3 && it->type == TOOL && it->priority >= 5) {
                strncpy(to_remove[rem_count++], it->name, MAX_NAME_LEN);
                consumed_wood++;
            } else if (consumed_food < 2 && it->type == FOOD) {
                strncpy(to_remove[rem_count++], it->name, MAX_NAME_LEN);
                consumed_food++;
            } else if (consumed_weapon < 1 && it->type == WEAPON && it->priority >=7) {
                strncpy(to_remove[rem_count++], it->name, MAX_NAME_LEN);
                consumed_weapon++;
            }
        }
        /* Remove marked */
        for (int r = 0; r < rem_count; ++r) {
            inv_remove_by_name(inv, to_remove[r]);
        }
        printf("Torre construída com sucesso! Você escapou da ilha!\n");
        printf("FIM DE JOGO: VITÓRIA\n");
        exit(0);
    } else {
        printf("\nRecursos insuficientes para construir a torre.\n");
        printf("Requisitos: 3 ferramentas de qualidade (tool prio>=5), 2 alimentos, 1 arma forte (prio>=7).\n");
    }
}

/* Compare searching in linked list (linear) vs binary search in sorted array by name */
void compare_searches(InventoryArray *inv, InventoryList *list) {
    if (inv->size == 0 && list->size == 0) { printf("Ambos inventários vazios.\n"); return; }
    char target[MAX_NAME_LEN];
    printf("Digite o nome do item para buscar (ex: apple): ");
    if (!fgets(target, sizeof(target), stdin)) return;
    target[strcspn(target, "\n")] = '\0';
    if (strlen(target) == 0) return;

    /* linear search in list */
    list->ops = 0;
    int found_list = list_linear_search_by_name(list, target);
    unsigned long ops_list = list->ops;

    /* binary search in array: must sort by name first */
    inv->ops = 0;
    inv_selection_sort(inv, 0); /* sort by name */
    int found_idx = inv_binary_search_by_name(inv, target);
    unsigned long ops_array = inv->ops; /* ops counted during selection sort only (we didn't count binary search steps) */

    printf("\nResultado busca linear (lista): %s | ops percorridas=%lu\n", found_list ? "ENCONTRADO" : "NAO", ops_list);
    printf("Resultado busca binária (array): %s | ops (ordenação sel. sort)=%lu (binary-search steps não contadas)\n",
           found_idx >= 0 ? "ENCONTRADO" : "NAO", ops_array);

    if (found_idx >= 0) {
        printf("Item encontrado no array (índice %d): %s\n", found_idx, inv->items[found_idx].name);
    }
}

/* Demo fill (for quick testing) */
void demo_fill(InventoryArray *inv) {
    inv_add(inv, make_item("apple", FOOD, 3));
    inv_add(inv, make_item("canned_food", FOOD, 5));
    inv_add(inv, make_item("water_bottle", FOOD, 4));
    inv_add(inv, make_item("stick", TOOL, 2));
    inv_add(inv, make_item("rope", TOOL, 6));
    inv_add(inv, make_item("wood_plank", TOOL, 5));
    inv_add(inv, make_item("knife", WEAPON, 7));
    inv_add(inv, make_item("axe", WEAPON, 9));
}

/* ---------- UI / loop principal ---------- */

void print_menu(void) {
    printf("\n=== Ilha Hostil - Menu ===\n");
    printf("1) Scavenge (procurar item aleatório)\n");
    printf("2) Listar inventário (array)\n");
    printf("3) Listar inventário (lista encadeada)\n");
    printf("4) Sort (Selection Sort) inventário (array)\n");
    printf("5) Buscar item (comparar lista vs array)\n");
    printf("6) Transferir array -> lista (copiar itens)\n");
    printf("7) Remover item por nome (array)\n");
    printf("8) Construir torre de fuga (tenta escapar)\n");
    printf("9) Demo: preencher inventário (exemplos)\n");
    printf("0) Sair\n");
    printf("==========================\n");
    printf("Escolha: ");
}

int main(void) {
    srand((unsigned)time(NULL));
    InventoryArray *inv = inv_create();
    InventoryList *list = list_create();

    char line[128];
    int running = 1;
    while (running) {
        print_menu();
        if (!fgets(line, sizeof(line), stdin)) break;
        int choice = atoi(line);
        switch (choice) {
            case 1:
                scavenge_random(inv);
                break;
            case 2:
                inv_print(inv);
                printf("Contador ops (array) = %lu\n", inv->ops);
                break;
            case 3:
                list_print(list);
                printf("Contador ops (list) = %lu\n", list->ops);
                break;
            case 4: {
                printf("Ordenar por (0=name,1=type,2=priority): ");
                if (!fgets(line, sizeof(line), stdin)) break;
                int key = atoi(line);
                inv->ops = 0;
                inv_selection_sort(inv, key);
                printf("Inventário ordenado. Ops (seleção sort) = %lu\n", inv->ops);
                inv_print(inv);
                break;
            }
            case 5:
                compare_searches(inv, list);
                break;
            case 6: {
                /* copy array items into list (prepend each) */
                for (int i = 0; i < inv->size; ++i) list_add(list, inv->items[i]);
                printf("Transferido array -> lista (lista agora size=%d)\n", list->size);
                break;
            }
            case 7: {
                printf("Nome do item para remover (array): ");
                if (!fgets(line, sizeof(line), stdin)) break;
                line[strcspn(line, "\n")] = '\0';
                if (inv_remove_by_name(inv, line)) printf("Removido.\n");
                else printf("Item nao encontrado.\n");
                break;
            }
            case 8:
                build_escape_tower(inv);
                break;
            case 9:
                demo_fill(inv);
                printf("Demo preenchida. Use '2' para ver o inventário.\n");
                break;
            case 0:
                running = 0;
                break;
            default:
                printf("Escolha inválida.\n");
        }
    }

    /* cleanup */
    inv_free(inv);
    list_free(list);
    printf("Saindo... boa sorte!\n");
    return 0;
}

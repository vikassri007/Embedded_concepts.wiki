Welcome to the Embedded_concepts wiki!

A sample Source code to implement memory allocator 

#include <stddef.h>
#include <stdint.h>

#define MEMORY_POOL_SIZE 65536  // 64 KB
#define MIN_BLOCK_SIZE 32       // Smallest block size (32 bytes)
#define MAX_LEVELS 11           // Log2(MEMORY_POOL_SIZE / MIN_BLOCK_SIZE)

typedef struct BlockHeader {
    struct BlockHeader* next;
} BlockHeader;

static uint8_t memory_pool[MEMORY_POOL_SIZE];
static BlockHeader* free_list[MAX_LEVELS];

void init_memory_pool() {
    for (int i = 0; i < MAX_LEVELS; i++) {
        free_list[i] = NULL;
    }
    free_list[MAX_LEVELS - 1] = (BlockHeader*)memory_pool;
    free_list[MAX_LEVELS - 1]->next = NULL;
}

void* allocate(size_t size) {
    // Determine the appropriate block level
    int level = 0;
    size_t block_size = MIN_BLOCK_SIZE;
    while (block_size < size + sizeof(BlockHeader)) {
        block_size <<= 1;
        level++;
    }

    // Find a free block at the desired level or higher
    int current_level = level;
    while (current_level < MAX_LEVELS && free_list[current_level] == NULL) {
        current_level++;
    }

    if (current_level == MAX_LEVELS) {
        return NULL; // Out of memory
    }

    // Split blocks down to the desired level
    while (current_level > level) {
        BlockHeader* block = free_list[current_level];
        free_list[current_level] = block->next;
        current_level--;
        BlockHeader* buddy = (BlockHeader*)((uintptr_t)block + (1 << (current_level + 5)));
        buddy->next = free_list[current_level];
        free_list[current_level] = buddy;
    }

    BlockHeader* block = free_list[level];
    free_list[level] = block->next;
    return (void*)(block + 1);
}

void deallocate(void* ptr) {
    if (ptr == NULL) return;
    BlockHeader* block = (BlockHeader*)ptr - 1;

    // Determine the block level
    int level = 0;
    size_t block_size = MIN_BLOCK_SIZE;
    while ((uintptr_t)block & block_size) {
        block_size <<= 1;
        level++;
    }

    // Coalesce buddies
    BlockHeader* buddy;
    while (level < MAX_LEVELS - 1) {
        buddy = (BlockHeader*)((uintptr_t)block ^ block_size);
        BlockHeader** current = &free_list[level];
        while (*current && *current != buddy) {
            current = &(*current)->next;
        }
        if (*current == buddy) {
            *current = buddy->next;
            block = (BlockHeader*)((uintptr_t)block & ~(block_size));
            block_size <<= 1;
            level++;
        } else {
            break;
        }
    }

    block->next = free_list[level];
    free_list[level] = block;
}


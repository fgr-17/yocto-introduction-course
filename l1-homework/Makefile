# Build main and the shared library it calls.
# Host build: make
# Cross build: make CROSS_COMPILE=../../aarch64--glibc--stable-2026.08-1/bin/aarch64-linux-

CROSS_COMPILE ?=
CC            := $(CROSS_COMPILE)gcc
CFLAGS        ?= -Wall -Wextra
LDFLAGS       ?=

BUILD  := build
TARGET := $(BUILD)/hello
LIB    := $(BUILD)/libmessage.so

.PHONY: all clean

all: $(TARGET)

$(BUILD):
	mkdir -p $@

$(TARGET): $(BUILD)/main.o $(LIB)
	$(CC) $(LDFLAGS) -o $@ $(BUILD)/main.o -L$(BUILD) -lmessage -Wl,-rpath,'$$ORIGIN'

$(LIB): $(BUILD)/message.o | $(BUILD)
	$(CC) -shared -o $@ $(BUILD)/message.o

$(BUILD)/main.o: main.c message.h | $(BUILD)
	$(CC) $(CFLAGS) -c -o $@ main.c

$(BUILD)/message.o: message.c | $(BUILD)
	$(CC) $(CFLAGS) -fPIC -c -o $@ message.c

clean:
	rm -rf $(BUILD)

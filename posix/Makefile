# posix/Makefile — build the two Cosmopolitan APE binaries.
# Toolchain: cosmocc pinned in ../cosmocc.mk; fetch it with `make toolchain`.

include ../cosmocc.mk
COSMOCC_DIR ?= ../.cosmocc/$(COSMOCC_VERSION)
ifeq ($(origin CC),default)
CC := $(COSMOCC_DIR)/bin/cosmocc
endif
ifeq ($(filter toolchain clean,$(MAKECMDGOALS)),)
ifeq ($(findstring (GCC) $(COSMOCC_GCC),$(shell $(CC) --version 2>/dev/null)),)
$(error $(CC) is not cosmocc $(COSMOCC_VERSION); run: make toolchain)
endif
endif
CFLAGS  ?= -O2 -Wall -Wextra
BIN     := bin
SRC     := src
BINS    := $(BIN)/jsonx.com $(BIN)/llm_bridge.com

.PHONY: all test clean toolchain
all: $(BINS)

$(BIN)/%.com: $(SRC)/%.c | $(BIN)
	$(CC) $(CFLAGS) -o $@ $<

$(BIN):
	mkdir -p $(BIN)

test: all
	sh test/run-tests.sh

toolchain:
	@sh ../build/download-cosmocc.sh $(COSMOCC_DIR) $(COSMOCC_VERSION) $(COSMOCC_SHA256)
	@echo "cosmocc $(COSMOCC_VERSION) ready: $(abspath $(COSMOCC_DIR))/bin"

clean:
	rm -f $(BINS) $(BIN)/*.aarch64.elf $(BIN)/*.com.dbg

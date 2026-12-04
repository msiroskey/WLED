# Host unit tests for wled00/src/WLEDpixelBus/G35Protocol.h
# Usage (from the repo root): make -C tools/g35/host-test

CXX      ?= g++
CXXFLAGS := -std=c++17 -O2 -Wall -Wextra -Werror -DWLED_ENABLE_G35 -I../../../wled00/src/WLEDpixelBus
TARGET   := test_g35_protocol
DEPS     := test_g35_protocol.cpp g35_vectors.h ../../../wled00/src/WLEDpixelBus/G35Protocol.h

.PHONY: all test clean

all: test

test: $(TARGET)
	./$(TARGET)

$(TARGET): $(DEPS)
	$(CXX) $(CXXFLAGS) -o $@ test_g35_protocol.cpp

clean:
	rm -f $(TARGET)

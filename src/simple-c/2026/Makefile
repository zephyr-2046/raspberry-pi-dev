CXXFLAGS ?= -std=c++17 -Wall -Wextra

my_app: main.cpp
	$(CXX) $(CXXFLAGS) main.cpp -o $@

.PHONY: check clean

check: my_app
	./my_app

clean:
	rm -f my_app

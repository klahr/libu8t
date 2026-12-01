# libu8t

## Table of Contents
- [Description](#description)
- [Install](#install)
- [Usage](#usage)
- [Documentation](#documentation)
- [Maintainers](#maintainers)
- [Contributing](#contributing)

## Description
Tokenizer C library with UTF-8 support.

## Install
```bash
$ git clone https://github.com/klahr/libu8t
$ cd libu8t/
$ cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
$ cmake --build build
$ sudo cmake --install build
```

### Testing
Run the test suite with CTest:
```bash
$ cd build
$ ctest
```

Run tests in parallel (faster):
```bash
$ ctest -j$(nproc)
```

Run with verbose output:
```bash
$ ctest --verbose
```

Run specific tests:
```bash
$ ctest -R test_numbers
```

## Usage
```c
// example.c

#include <u8t/scanner.h>

int main(void) {
	const char* src = "var x = 42;";

	u8t_scanner s;
	u8t_scanner_init(&s, src);

	char32_t token;
	while ((token = u8t_scanner_scan(&s)) != U8T_EOF) {
		size_t n;
		switch (token) {
			case U8T_IDENTIFIER:
				printf("Identifier: %s\n", u8t_scanner_token_text(&s, &n));
				break;
			case U8T_INTEGER:
				printf("Integer   : %s\n", u8t_scanner_token_text(&s, &n));
				break;
			case U8T_STRING:
				printf("String    : %s\n", u8t_scanner_token_text(&s, &n));
				break;
			case U8T_FLOAT:
				printf("Float     : %s\n", u8t_scanner_token_text(&s, &n));
				break;
			default:
				printf("Token     : %c\n", token);
				break;
		}
	}

	return 0;
}
```
```bash
$ gcc -o example -lu8t example.c
```
```bash
$ ./example
Identifier: var
Identifier: x
Token     : =
Integer   : 42
Token     : ;
```

## Documentation
The API documentation can be generated using Doxygen. Files are located in the `docs/` directory.
```bash
$ doxygen Doxyfile
```

## Maintainers
[~klahr](https://github.com/klahr)

## Contributing
We enthusiastically encourage and welcome contributions.
Contributions are accepted under GPL-3.0-or-later WITH the
[Quadrate Embedding Exception](LICENSE-EXCEPTION).

## License
This project is licensed under the GNU General Public License, version 3 or
(at your option) any later version. See [COPYING](COPYING) for the full text.
As an additional permission, libu8t may be distributed as part of Quadrate's
`libqd` under any licence, subject to the conditions of the
[Quadrate Embedding Exception](LICENSE-EXCEPTION).

SPDX-License-Identifier: GPL-3.0-or-later WITH AdditionRef-Quadrate-Embedding-Exception

[nova-r8]: https://git.sr.ht/~klahr/nova-r8


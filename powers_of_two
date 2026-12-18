import math
import pytest


def is_power_of_two(n: int) -> bool:
    """
    My implementation of a function that determines if an integer input is a power
    of 2, which I came to by observing the output of math.log2() is a float and
    wondering what happens when you do res == int(res).

    AI recommends actually calling .is_integer() on the output of math.log2(), which
    is a method I did not know existed that can be called on a float.

    For a function like this, the best design is to do nothing other than return a
    boolean; the caller should expect a boolean answer about whether n belongs
    to the set of powers of 2, thus a boolean should be returned for negative
    numbers and 0 instead of raising an exception, these inputs are not powers
    of two after all, and the caller should not have to handle an exception.
    """
    if n <= 0:
        return False
    res = math.log2(n)
    return res == int(res)

def main():
    for i in range(-1, 10):
        print(f"i={i} -> {is_power_of_two(i)}")


@pytest.mark.parametrize("n, expected", [
    # negative and 0
    (-100, False),
    (-1, False),
    (0, False),

    # powers of 2
    (1, True),
    (2, True),
    (4, True),
    (8, True),
    (16, True),
    (64, True),
    (256, True),
    (1024, True),
    (2**40, True),

    # non-powers of two
    (3, False),
    (5, False),
    (6, False),
    (7, False),
    (9, False),
    (255, False),
    (1025, False),
])
def test_is_power_of_two(n: int, expected: bool):
    assert is_power_of_two(n) is expected


if __name__ == '__main__':
    main()

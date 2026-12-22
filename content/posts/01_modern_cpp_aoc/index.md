---
title: "Practicing Modern C++ with Advent of Code"
draft: false 
date: 2026-12-22T21:16:00.000Z
description: "Using the Advent of Code 2026 event to practice modern C++."
categories:
  - Programming
tags:
  - C++ 
  - AOC 2026
---
I'd probably say C is my favorite programming language, and this is only partially biased by my joy of building embedded systems. I always describe it as having a relatively low skill floor (if you know anything about how computers work), but a spectacularly high skill ceiling. Despite C providing you the opportunity to shoot yourself in the foot on occasion, it is this opportunity that allows you to create really clever, performant, and cool software. 

Almost all of the C++ I've written, professionally, at school, or on personal projects, has employed some variation of what you would call "C-style" C++: C with a few conveniences. Eskill Steenberg has a great [talk](https://youtu.be/443UNeGrFoM) tangentially related to this, where he discusses how he writes C using the C89 standard to ensure his code performs for decades. I almost entirely agree with him, and have a lot of respect for the quality of software he is able to produce. However, there are many language features of C++ that I enjoy utilizing because they make me a more productive programmer. For example, I use `std::string` because it beats juggling `char` buffers, and `std::vector` as an easy-to-use container. At the same time, there are many parts of C++ I dislike, like RAII and the verbosity of lots of its modern features. For the longest time, I've been sitting in this middle ground where I write C++ like C and remain ignorant to its newer features. Finally, my curiosity has gotten the best of me, and I've decided to dive into modern C++ features, like ranges and views, to see what they offer. Are they a better way to write code, or just a different, more confusing one?

[Advent of Code](https://adventofcode.com/) turned out to be a good test bed to learn modern C++. The puzzles are small and self-contained. I've decided to solve [Day 1](https://adventofcode.com/2026/day/1) twice, with one solution written in a very basic "C-style", and another solution where I force myself to use as many modern C++ features as possible. Obviously, the modern C++ solution may not be the most optimal, as I am trying to educate myself on these features as I go.

{{<alert info>}}
I am learning these C++ features as I go, consulting cppreference as much as I can. I do not think my proposed solution is the absolute best or most optimal, but it's my first crack at leveraging some of these newer features.
{{</alert>}}

## The problem

Read the problem description for the Day 1 challenge on the [AOC website](https://adventofcode.com/2026/day/1). The TL;DR is that we have an input of integer IDs, one per line, and we must provide:

1. The product of the three IDs that appear **most** often.
2. The product of the three IDs that appear **least** often.

Both answers come from the same idea: count how often each ID appears, order the IDs by that count, and multiply the IDs at either end.

## The setup

Both implementations live in the same C++ file `day01.cpp`. A preprocessor guard picks which one gets compiled, and both are named `day01_solution`, so `main` is the same for each: 

```cpp
int main()
{
    const std::string input_path{ "day01/input.in" };

    return day01_solution(input_path);
}
```

```sh
# Modern Implementation
g++ -std=c++23 -Wall -DMODERN -Icommon day01/day01.cpp common/common.cpp -o day01

# C-style Implementation
g++ -std=c++23 -Wall day01/day01.cpp -o day01
```

Both versions print the same answers for my puzzle input.

## The modern implementation

The modern version leans on two small helpers I've written in a shared `common/` library: `parse_input_lines`, which reads a file into a `std::vector<std::string>`, and `parse_int`, which wraps `std::from_chars`. Both return `std::expected`, so each call gives back either a value or a typed `parse_error`. I am of the opinion that using `std::expected` is overkill for this; however, in the context of trying to swallow as much modern C++ as possible, I am using it.

```cpp
std::expected<std::vector<std::string>, parse_error>
parse_input_lines(const std::filesystem::path &path)
{
    std::ifstream file{ path };
    if (!file.is_open())
    {
        return std::unexpected(parse_error::file_open_failed);
    }

    std::vector<std::string> lines{};
    for (std::string line; std::getline(file, line);)
    {
        lines.push_back(std::move(line));
    }

    return lines;
}

std::expected<int, parse_error> parse_int(std::string_view str)
{
    int result{};
    const auto end = str.data() + str.size();
    const auto [ptr, ec] = std::from_chars(str.data(), end, result);
    if (ec != std::errc{} || ptr != end)
    {
        return std::unexpected(parse_error::invalid_input);
    }

    return result;
}
```

### Reading and counting

```cpp
std::unordered_map<int, int> id_counts;

const auto lines = parse_input_lines(input);
if (!lines)
{
    std::cerr << "ABORT: " << parse_error_message(lines.error()) << "\n";
    return EXIT_FAILURE;
}

for (const auto &line : lines.value())
{
    const auto id = parse_int(line);
    if (!id)
    {
        std::cerr << "ABORT: " << parse_error_message(id.error()) << "\n";
        return EXIT_FAILURE;
    }

    id_counts[id.value()] += 1;
}
```

The problem description screams hash maps, so I'm using `std::unordered_map<int, int>`. Each unique ID in the input corresponds to a unique key in the hash map, and each key's value is the number of times that key appears in the input. I had to double-check that writing to a key that doesn't exist inserts the key with a default-constructed value, 0 in the case of an integer.

### Sorting and answering

```cpp
std::vector<std::pair<int, int>> id_vec(id_counts.begin(), id_counts.end());
std::ranges::sort(id_vec, std::ranges::greater{}, &std::pair<int, int>::second);

auto q1 = std::ranges::fold_left(
    id_vec | std::views::take(3) | std::views::keys, 1, std::multiplies{});

auto q2 = std::ranges::fold_left(
    id_vec | std::views::reverse | std::views::take(3) | std::views::keys, 1,
    std::multiplies{});
```

This is the part I was most curious about, using `std::ranges` and `std::views` to implement lazily evaluated algorithm pipelines to solve the problem with as few copies as possible. Initially I wasn't too keen on having to copy the hash map into a `std::vector<std::pair<int, int>>`, but after some searching online, this seems to be the standard way of approaching it. My initial pass on this solution was to use a local lambda as a comparator function for `std::ranges::sort` to compare the second element (count) on each pair in the vector. I felt like there had to be a cleaner way of accomplishing this, and that's when I learned about C++ **projections**.

Daniel Gómez Vergel describes projections succinctly as: 


> A projection is a transformation that an algorithm applies before inspecting the values of elements. This transformation need not modify the original elements. It may, for example, be a function object or a pointer to a data member. Projections make it possible, for instance, to sort objects according to the ordering of one of their data members. [^1]

[^1]: https://dgvergel.github.io/2026/10/31/algorithm-design-with-concepts/

To put it simply, I can provide `&std::pair<int, int>::second`, a pointer to a pair's second data member, as a projection to the sorting function and then use the `std::ranges::greater{}` comparator function provided out of the box with C++20. I really like this. The "functional" style of programming supported by these modern C++ features is something I actually had a lot of fun learning about and writing.

Back to the solution, the answers to the problem are each a single expression using `std::views` and their composable pipe syntax. `id_vec | std::views::take(3) | std::views::keys` reads left to right as "take the top three from the list, keep only the IDs". `fold_left` then multiplies them together. None of the views copy anything; each one is a lightweight adaptor over `id_vec`. For question 2, asking for the product of the three least common IDs, simply adding `std::views::reverse` to the start of the pipeline provides the answer! 

This process of composing pipelines with views is incredibly intuitive, coming back to that functional style of programming. My only issue is the sheer number of options there are. I constantly found myself asking "I wonder if I could do this?", and then searching around online for the answer. I suppose through experience this will come more naturally to me.

## The C-style implementation

Since C does not provide a hash map out of the box, I am taking a slightly different approach to solving the problem. After parsing all IDs from the input file, each ID is sorted such that equal values sit next to each other. A separate loop then counts runs of IDs and stores each ID and its run length using a custom `IdCount` struct. A vector of these structures is effectively the `id_vec` from the modern C++ solution.

```cpp
struct IdCount 
{
    int id;
    int count;
};
```

The performance of this approach will be understandably worse than the modern C++ variant. Despite this, I am still going to compare their performance in a later section of this post as I think it still provides valuable insight into the modern C++ features and how their performance scales.

### Reading the file

```cpp
file = fopen(input_path.c_str(), "r");
if (file == NULL)
{
    fprintf(stderr, "ABORT: File Open Failed\n");
    return EXIT_FAILURE;
}

while (fgets(line, sizeof line, file) != NULL)
{
    size_t len = strlen(line);
    if (len > 0 && line[len - 1] == '\n')
    {
        line[--len] = '\0';
    }
    else if (!feof(file))
    {
        // No newline and not at EOF: the line did not fit in the buffer.
        fclose(file);
        fprintf(stderr, "ABORT: Invalid Input\n");
        return EXIT_FAILURE;
    }
    int id;
    if (!parse_id(line, &id))
    {
        fclose(file);
        fprintf(stderr, "ABORT: Invalid Input\n");
        return EXIT_FAILURE;
    }
    ids.push_back(id);
}
```

{{<alert warning>}}
The function <code>fopen</code> is deprecated in MSVC.
{{</alert>}}

I decided to integrate integer parsing directly into the main input reading loop for the sake of simplicity. As opposed to returning a vector of strings for each line in the input, we populate a vector of IDs for future sorting. Implementation-specific details to notice are that `fgets` needs a fixed-size buffer, so the code also has to notice when a line didn't fit. Also, every early return has to remember to call `fclose`. There are four `fclose` calls in this function. The modern version has none, because `std::ifstream` closes itself when it goes out of scope thanks to RAII. Someone may dislike needing repeated calls to `fclose` for each early return; however, I think there is value in being explicit about when the file is open and when it is closed. Regardless, I think this is one of those RAII cases that isn't too dangerous.

### Parsing an integer

Without `std::from_chars` or my `parse_int` helper, I used `strtol`. `strtol` is permissive by design, which caught me out:

```cpp
static int parse_id(const char *str, int *out)
{
    char *end;
    long value;

    // strtol skips leading whitespace and accepts '+'; reject both.
    if (str[0] != '-' && !isdigit((unsigned char)str[0]))
        return 0;

    errno = 0;
    value = strtol(str, &end, 10);
    if (end == str || *end != '\0' || errno == ERANGE || value < INT_MIN || value > INT_MAX)
        return 0;

    *out = (int)value;
    return 1;
}
```

Getting the same strictness as `std::from_chars` takes a manual check on the first character plus four separate failure conditions, one of which reads the global `errno`. The result comes back through an out-parameter, and success is a bare `1` or `0` that the caller can silently ignore (so +1 point for `std::expected` I guess).

### Counting without a hash map

As previously mentioned, in the absence of a hash map, we are sorting a vector of all IDs and counting runs of each unique ID to determine its count. The `qsort` function, provided through the C standard library, is used.

```cpp
qsort(&ids[0], ids.size(), sizeof(int), compare_ints_ascending);

for (i = 0; i < ids.size(); ++i)
{
    n = counts.size();
    if (n > 0 && counts[n - 1].id == ids[i])
    {
        counts[n - 1].count++;
    }
    else
    {
        IdCount entry = { ids[i], 1 };
        counts.push_back(entry);
    }
}
```

### Sorting and answering

`qsort` comparators are only provided parameters as `void*`, so all type information is lost. Every ordering needs its own hand-written comparator full of casts:

```cpp
static int compare_counts_descending(const void *a, const void *b)
{
    const IdCount *lhs = (const IdCount *)a;
    const IdCount *rhs = (const IdCount *)b;
    return (lhs->count < rhs->count) - (lhs->count > rhs->count);
}
```

```cpp
qsort(&counts[0], n, sizeof(IdCount), compare_counts_descending);

q1 = 1;
for (i = 0; i < 3; ++i)
    q1 *= counts[i].id;

q2 = 1;
for (i = 0; i < 3; ++i)
    q2 *= counts[n - 1 - i].id;
```

## Comparing the two

{{<alert warning>}}
Completely subjective opinion on my experience doing this exercise.
{{</alert>}}

### Where the modern style wins

- **Concise.** The modern `day01_solution` is about 80 lines (with comments and error handling). The C-style version, with its helpers and comparators, is about 140.
- **It says what, not how.** `views::reverse | views::take(3) | views::keys` states the intent directly. The C loop makes you work it out from index arithmetic.
- **Errors you can't ignore by accident.** `std::expected` carries either a value or a typed error, and `[[nodiscard]]` makes the compiler complain if you drop the result.
- **Type safety.** `std::ranges::sort` with a projection is fully typed. `qsort` erases types through `void*`, so a comparator that casts to the wrong struct still compiles without complaint.
- **Fewer silent pitfalls.** `std::from_chars` is strict by default. `strtol` needs care to avoid accepting `" +42"`.

### Where the C-style wins

- **Everything is on the page.** There's no hidden machinery. Every loop, comparison and allocation is right there. Stepping through it in a debugger is easy, and anyone who knows C can follow it.
- **Verbosity.** The modern version has fewer lines, but each line is dense. `std::ranges::fold_left(id_vec | std::views::reverse | std::views::take(3) | std::views::keys, 1, std::multiplies{})` is a single statement that packs in four namespaced names and three adaptors. Reading it requires knowing what each adaptor does, and in what order. The C loop is longer but has no prerequisites.
- **Learning curve.** Projections, range adaptors, `fold_left` (new in C++23) and `std::expected` (also C++23) are each a concept to learn. With my background, I had to look most of them up. The C version only needed things I already knew.
- **Compiler errors.** A mistake in a range pipeline can produce a wall of template and concept diagnostics. A mistake in a `for` loop gets a one-line error.
- **Toolchain requirements.** The modern version needs a recent compiler and standard library with C++23 support. The C-style version would compile almost anywhere.

### An algorithmic difference worth noting

As I previously alluded to, the two versions don't use the same algorithm. The modern one counts with a hash map, which is O(n) on average. The C-style one sorts first, which is O(n log n). On a 2,000-line input that won't matter much, but it does mean the performance comparison below is partly algorithm against algorithm, not just style against style.

## Performance analysis

{{<alert info "A note on AI assistance">}}
I set up the benchmarking for this section with help from an AI coding assistant (Claude) in an effort to become more familiar with the technology. It wrote the benchmark harness and the build-and-run script, and it ran the one-off measurements described below. Both solutions presented above were already finished before the benchmarking started. The results table below comes from running the build-and-run script against these solutions.
{{</alert>}}

### Methodology

Timing the whole executable from the outside turned out to be useless. Starting a process on Windows takes about 7 ms, while the actual solve takes about 0.1 ms. In a quick one-off check (100 runs of each build, timed by a throwaway script), the two builds came out at 7.18 ms and 7.09 ms.

The written benchmark times each solve inside the program instead. A small harness compiles `day01.cpp`, renames that file's `main` with `#define main day01_main`, and supplies its own. The harness:

- calls `day01_solution` 50 times as warm-up, then 2,000 times under `std::chrono::steady_clock`;
- sends the printed answers to `NUL`, so console output isn't part of the measurement;
- reports the min, median, 95th percentile and mean of the 2,000 samples.

Each run reads the input file again, from a warm OS file cache. The timings therefore include file I/O and parsing, but not disk latency.

The benchmark script `bench.sh` builds both variants at different optimization levels with `-std=c++23 -Wall -Wextra -pedantic` and prints the table below. Toolchain: g++ 15.2.0 (MSYS2 UCRT64) on Windows 11.

<!-- TODO: CPU model, power plan, and anything else running during the benchmark. -->

### Results

| Build | min (µs) | median (µs) | p95 (µs) | mean (µs) |
|---|---|---|---|---|
| C-style `-O0` | 213.1 | 236.6 | 327.7 | 249.4 |
| Modern `-O0` | 308.8 | 361.3 | 503.2 | 384.4 |
| C-style `-O2` | 177.4 | 191.7 | 242.8 | 199.4 |
| Modern `-O2` | 73.4 | 87.9 | 148.7 | 102.9 |

Comparing medians, the result flips depending on the optimization level:

- **At `-O0`, C-style wins.** The modern version is about 1.5× slower (361 µs against 237 µs). Without optimization, each range adaptor, projection and `std::expected` check is a real function call.
- **At `-O2`, modern wins.** The modern version is about 2.2× faster (88 µs against 192 µs).
- **Optimization helps the modern version far more.** Going from `-O0` to `-O2` makes it about 4.1× faster, but makes the C-style version only about 19% faster. The abstractions that cost so much at `-O0` are almost entirely optimized away.

### Where the C-style time goes

Why does the C-style version barely improve with optimization? To get a rough answer, the individual operations were timed in a separate micro-benchmark (`-O2`, best of 500 runs, on the same 1,983 IDs).

The following per-operation numbers are from a single one-off measurement performed by the AI coding assistant. The accuracy and precision of these numbers are unknown; however, I think there is value in including them as they provide rough insight into where time in the C-style solution is spent.

| Operation | Time (µs) |
|---|---|
| Read the file with `fopen` + `fgets` | 59 |
| Read the file with `std::ifstream` + `std::getline` | 38 |
| `qsort` 1,983 ints | 84 |
| `std::sort` 1,983 ints | 35 |

The C-style version spends most of its time inside C library code that it calls but doesn't compile itself. `-O2` can't do anything about that. `qsort` makes a call through a function pointer for every comparison, and the optimizer can't inline across it. `std::sort` is a template that's compiled together with its comparison, so the comparison inlines away. The C-style version also sorts *twice*: once over all 1,983 IDs, and again over the counts.

That brings back the caveat from earlier: the gap isn't all down to style. The modern version hashes first, so it only sorts the distinct IDs. The C-style version sorts the full list, because sorting is how it counts.

<!-- TODO: Optional control experiment: swap qsort for std::sort in a copy of the C-style version and
     see how much of the -O2 gap closes. That separates "qsort is slow" from "sort-and-count is slow". -->

## Conclusion

So what does this exercise tell us? Well, objectively we can see that the abstractions of the modern solution cost a lot without optimization and nothing with it. At `-O2`, the modern version is the faster of the two. However, I want to look at this exercise with a more subjective lens. 

I actually really enjoyed learning about these modern C++ features. Generally, I enjoy functional programming, and the process of composing these algorithm pipelines reminded me a lot of that. The fact that these pipelines reduce copies and can be evaluated lazily is simply an added bonus. However, I really hate how verbose modern C++ is. It's easy to read once you know the vocabulary, but anyone who knows how to program can read the C-style solution, and I think that's really important. We don't only write code to be interpreted by computers, but also by other humans, and I think some of these modern C++ features missed the mark on that. 

In conclusion, I am going to continue solving the AOC problems with modern C++ features[^2] because I think it's a valuable skill set to practice. Will my next project be written in modern C++? _I don't know_. I think it's time to re-evaluate my C++ style and see if some of these modern, functional-adjacent (non-OOP), features sneak into it. 

[^2]: https://github.com/EthanG78
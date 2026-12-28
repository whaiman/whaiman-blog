---
title: "How to Learn Hard Things: Understand First, Memorize Later"
published: 2026-12-29
description: A personal method for learning hard things - take a topic apart, keep asking why until you reach the foundation, then come back to the big picture.
tags: [Learning, Fundamentals, Programming]
category: Guides
draft: false
---

*How I take complex topics apart and keep digging until I understand why they work*

In C, the order of fields in a struct can change its size. You can memorize the rule for that, or you can ask why, and then the answer takes you down to how a processor reads memory. I learn by asking why until the answers stop leading anywhere new. I've done this since 2020, first at school, then at university and in programming, and I only noticed the pattern in 2026. This article describes it.

I mostly write for myself, as a way to put things in order, so this is partly a note to my future self. If it's useful to you as well, even better.

## A caveat

I haven't created a new educational theory. "Decomposition" and "Fundamental Bottom-Up Learning" are names I came up with for myself. They describe my experience rather than established terms, and similar ideas have surely been known for a long time in engineering, mathematics, and pedagogy. Everything I say about how useful this approach is comes from my own experience. I haven't done any research, and I'm not claiming it will work for everyone.

## Starting with the big picture

When I meet an unfamiliar topic, I first find out five things: what it is, why it exists, what problems it solves, how it works in general terms, and where it is used. I read documentation, articles, and other people's explanations. I don't need the internal mechanisms yet. It's enough to form an initial picture and decide whether the topic interests me and whether it will be useful.

If it does, I start going deeper. Suppose I had just heard about computers for the first time. I would first find out what kind of device it is and what you can do with it. Then I would become curious about what it consists of: processor, memory, storage, motherboard. Questions about the parts themselves would follow: how a processor executes instructions, and how so many elements fit on such a tiny area.

At the same time I would be drawn to the practical side: what kinds of programs exist and how they are written. That path could lead to a first website on .NET, then to C/C++, and then to assembly. There is no plan drawn up in advance. Each answer opens the next direction.

## Decomposition

By decomposition I mean splitting a complex object into parts that can be studied separately. I usually don't build a formal scheme. It takes shape on its own as I get to know the subject.

A computer, for example, splits into hardware and software. Hardware splits further into the processor, memory, and storage. Software splits into the operating system and application programs. The processor can be taken apart too: architecture, registers, the arithmetic logic unit, the control unit, cache. I don't define the structure in advance. It gets refined with every new piece of knowledge.

The point is that a large complex system can't be understood all at once. Instead of one incomprehensible object, you get a set of specific questions, and each can be worked on separately.

## Fundamental Bottom-Up Learning

This is the main part of my approach. Once the part I need has been singled out, I move from a high level of abstraction toward what it rests on. "Fundamental" here doesn't mean "study everything down to elementary particles." I simply find out how and why an object works, which principles it is based on, and which mechanisms stand behind it.

My principle is this: knowing how to use something is not enough for me, I want to understand why it is built that way. If answering a question means going down several levels of abstraction and getting into a neighboring field, I go down, and then I come back to the original question.

The questions I ask along the way are roughly these:

1. What is this mechanism?
2. What problem does it solve?
3. How does it work and what is it made of?
4. How do its parts interact?
5. Why is it built this way?
6. Which principles is it based on?
7. What limitations does it have and what causes them?

An answer to one question usually gives rise to the next. I keep going until I understand enough to explain the original mechanism.

### Example: memory alignment in C and Rust

Take this structure:

```c
#include <stdint.h>

struct Foo {
    uint8_t  a;
    uint64_t b;
    uint16_t c;
};
```

Many people know that the order of fields affects the size of a struct, and remember the rule: put the larger fields first. Here is what the compiler does with this one on x86-64, where `uint64_t` must sit at an address divisible by 8:

- `a`: 1 byte
- padding: 7 bytes
- `b`: 8 bytes
- `c`: 2 bytes
- padding: 6 bytes

That's 24 bytes for 11 bytes of data. Reorder the fields as `b`, `c`, `a` and you get 16. Other platforms can give different numbers, because C leaves alignment to the implementation. What C does guarantee is that the fields stay in the order you declare them.

The rule is easy to memorize. I want to understand where it comes from, and the questions line up in a chain:

- Why does the order of fields change the size? Because of memory alignment.
- What is alignment, and why do types have requirements for addresses? Here I have to figure out how a processor reads and writes data.
- How does a processor work with RAM at all? That brings in memory organization, addressing, and data loading.

Alignment means that a value has to start at an address that suits its type. For an 8-byte type, that's an address divisible by 8. The compiler adds padding to make this true for every field.

Why the requirement exists depends on the hardware. A processor fetches memory in fixed-size chunks, and a value that straddles two chunks costs extra work. Some processors handle that quietly and run slower, others refuse such accesses outright. Alignment rules keep values from straddling chunks.

The padding at the end has its own reason. Put `Foo` in an array, and the second element must also start at a multiple of 8. So the compiler rounds the size of the struct up to a multiple of its alignment, and that's where the last six bytes come from.

The original question about field placement turned out to be a question about levels far below language syntax. When I return to `Foo`, I no longer just remember a recommendation. I can see where the padding comes from and what consequences it has.

Rust handles this differently. For a struct without `#[repr(C)]`, you can write the fields in whatever order reads best, and the compiler is free to arrange them in memory as it sees fit. It can use that freedom to cut padding. The flip side is that the layout isn't guaranteed, so you shouldn't rely on it. When you do need a fixed one, for example to pass the struct to C code, you add `#[repr(C)]`:

```rust
#[repr(C)]
struct Foo {
    a: u8,
    b: u64,
    c: u16,
}
```

Now the fields stay in declaration order and the layout follows the C rules, so on the same platform this struct is 24 bytes, as in C. The padding is still there. `#[repr(C)]` doesn't remove it, it makes the layout predictable.

Knowing why alignment exists makes both choices easier to read. The compiler is free to shuffle fields to save space, and you ask for the C rules only when something outside Rust depends on the exact layout.

All of this helps me work with memory more deliberately in C, C++, Go, and Rust.

### Example: a formula in physics

The formula for uniform motion, `S = v · t`, is easy to memorize, but I want to understand what stands behind it.

What is speed? It is the distance covered per unit of time. If an object moves at a constant speed, each unit of time adds the same distance. Over `t` units of time, the total distance is therefore `v · t`.

This also shows why the formula applies to constant speed and why the units of measurement have to be consistent. If speed is measured in meters per second, time must be measured in seconds to get distance in meters.

The formula stops being a set of symbols and becomes a consequence of an idea I understand.

### Example: a programming language

You can learn C++ syntax and use the standard library without going deep. But if I need the language for the long term, I want to know what happens between source code and an executable, how memory is organized, how pointers and references work, how memory is allocated and freed, and how a program interacts with the operating system and the processor.

This helps me find bugs and understand how a program behaves. You don't need to study transistor physics for that. But if a specific problem demands that level, I'm ready to go down there too.

## Down and back up

The word "bottom-up" is a little misleading, because in practice I move in both directions. First I get acquainted with the subject at a high level. Then I go down to the mechanisms. Then I return to the original concept.

The last step is especially important. A person can know that a certain operation in a language works a certain way and use it, but their understanding is limited to the abstraction they were given. When I return to a concept after going down, it no longer looks like a set of rules: I can explain how it works inside.

I don't consider this return a separate method or a deliberate stage. It's simply the result of having studied the foundation.

## Understand first, memorize later

I find it hard to memorize definitions, formulas, and terms without understanding their meaning. When the meaning is clear, memorizing is much easier.

This is most noticeable before exams. Sometimes I have barely done anything in a course all semester and open the lecture notes for the first time shortly before the exam. I don't just memorize the formulas. I find out what they mean, why they are needed, and why they are formulated this way. After that, it's easier to retell the material in my own words and answer follow-up questions. Memorization doesn't go away, it just rests on understanding.

## Depth depends on the task

I don't apply this approach to everything, and I don't try to take apart every concept I come across down to the smallest detail. Depth is determined by interest, necessity, and practical value.

A language, framework, or algorithm that I intend to use, I study more deeply. Where a general understanding or knowledge of one specific mechanism is enough, I stop there.

Sometimes I choose the depth deliberately, and sometimes I just follow the questions that come up until things become clear. That's fine.

## What it gives me

Over several years I've noticed these effects:

- **Understanding of principles.** I know not only the rules but also what they rest on.
- **Easier memorization.** Information that connects to what I already know and has an explanation sticks better than a pile of unrelated facts.
- **Easier recall.** An explanation can be reconstructed from principles instead of recalling a memorized wording.
- **More deliberate application.** When I understand how a tool is built, it's easier to choose solutions and diagnose problems.
- **Transfer of knowledge.** Studying one field fundamentally helps with others. Mathematics, for example, serves as a language for many sciences, while physics and philosophy offer general ways of reasoning about the world. When I take one of them down to its principles, I often recognize familiar ideas in neighboring fields. Sometimes this lets me connect things that seem unrelated at first glance.
- **Independence.** Instead of looking for a ready-made answer, you can investigate a question by asking follow-up questions.

## A recipe

I don't follow this as a strict procedure, and the order shifts as I go. But if I had to write it down, it would look like this.

1. **Get the big picture.** Find out what the thing is, what problem it solves, and where it's used. Don't try to understand how it works yet. The goal at this stage is to decide whether the topic is worth your time.

2. **Split it into parts.** A rough list of components is enough. You don't need a complete map upfront. It gets corrected as you learn.

3. **Pick one part and ask how it works and why it's built that way.** Not "what's the rule for struct field order", but "why does the order change the size at all".

4. **Keep asking why until you can answer the original question.** If the explanation relies on a concept you don't know, learn that one too, then come back. How deep to go depends on the question. For the struct, it meant understanding alignment and how processors access memory, not transistor physics.

5. **Go back and explain the original thing again.** If you can now explain it from the principles you just learned, the gap is closed. If you can't, something is still missing.

6. **Use it.** Solve a problem or explain the material in your own words. Whatever you still don't understand will show up here.

The main way this goes wrong is digging for its own sake. Each step down should bring you closer to answering the original question. If it doesn't, go back up.

## The catch

This takes time. If I open a subject for the first time a week before an exam, I'm slower than someone who attended the lectures, because I have to build my understanding from the foundations rather than rely on knowledge accumulated throughout the semester.

I'm not claiming this is the fastest way to learn. I use it when I know I'll need the knowledge later, and then the time has paid off for me: what I understand, I remember and can explain.

This is my experience, not a study, so treat the recipe as something to try and adjust.

If you want to try it, start small. Pick one rule you've been memorizing and ask why it exists.

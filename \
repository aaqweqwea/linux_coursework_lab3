#!/usr/bin/env bash
set -euo pipefail

script_dir="$(cd -- "$(dirname -- "$0")" && pwd)"
out_file="$script_dir/random_numbers.txt"

: > "$out_file"

for _ in 1 2 3 4 5; do
  echo "$((RANDOM + 1))" >> "$out_file"
done

echo "Generated numbers:"
cat "$out_file"

min_val="$(sort -n "$out_file" | head -n 1)"
printf '%s\n' "$min_val" > "$out_file"

echo "Only the smallest number remains:"
cat "$out_file"

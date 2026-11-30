import os
import time
import csv
import statistics
import psutil
RAM_GB = 32
TRIALS = 5
OUTPUT = "benchmark_results"
os.makedirs(OUTPUT, exist_ok=True)
results = []
def get_swap():
    try:
        return psutil.swap_memory()
    except Exception:
        return None
print("RAM PERFORMANCE BENCHMARK")
for trial in range(1, TRIALS + 1):
    print(f"\nTrial {trial}/{TRIALS}")
    memory = psutil.virtual_memory()
    swap = get_swap()

    data = bytearray(128 * 1024 * 1024)

    start = time.perf_counter()
    for i in range(0, len(data), 4096):
        data[i] = 1
    scan_time = (time.perf_counter() - start) * 1000

    start = time.perf_counter()
    result = sum(i * i for i in range(2_000_000))
    task_time = (time.perf_counter() - start) * 1000

    results.append({
        "RAM_GB": RAM_GB,
        "Trial": trial,
        "Used_RAM_GB": round(memory.used / 1024**3, 2),
        "RAM_Percent": memory.percent,
        "Swap_GB": round(swap.used / 1024**3, 2) if swap else -1,
        "Swap_Percent": swap.percent if swap else -1,
        "Scan_Latency_ms": round(scan_time, 3),
        "Completion_Time_ms": round(task_time, 3)
    })

    del data

    print("RAM:", memory.percent, "%")
    print("Swap:", results[-1]["Swap_Percent"])
    print("Scan:", round(scan_time, 3), "ms")
    print("Task:", round(task_time, 3), "ms")

# Save raw results
with open(os.path.join(OUTPUT, "raw_results.csv"),
          "w", newline="") as file:
    writer = csv.DictWriter(file, fieldnames=results[0].keys())
    writer.writeheader()
    writer.writerows(results)

# Statistical summary
metrics = [
    "Used_RAM_GB", "RAM_Percent",
    "Swap_GB", "Swap_Percent",
    "Scan_Latency_ms", "Completion_Time_ms"
]

summary = []

for metric in metrics:
    values = [r[metric] for r in results if r[metric] != -1]

    if values:
        summary.append({
            "Metric": metric,
            "Mean": round(statistics.mean(values), 3),
            "SD": round(statistics.stdev(values), 3) if len(values) > 1 else 0,
            "Min": min(values),
            "Max": max(values)
        })

with open(os.path.join(OUTPUT, "statistical_summary.csv"),
          "w", newline="") as file:
    writer = csv.DictWriter(file, fieldnames=summary[0].keys())
    writer.writeheader()
    writer.writerows(summary)

print("\nBENCHMARK COMPLETED!")
print("Results saved in:", OUTPUT)
# Research-Challenge-

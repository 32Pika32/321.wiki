import random

nums = [random.randint(1, 100) for _ in range(10)]
print("Before sorting:", nums)

for i in range(len(nums)):
    nums[i] = ~nums[i]

nums.sort()
for i in range(len(nums)):
    nums[i] = ~nums[i]

print("After sorting:", nums)


# Python for DevOps & Cloud Automation Reference

Crisp guide to Core Python, OOP, Decorators/Generators, Concurrency, File/Error Handling, Azure SDK for Python, DevOps scripting libraries, and `pytest`.

---

## 1. Environments & Package Management (`venv` / `pip`)

```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows PowerShell: .venv\Scripts\Activate.ps1
pip install azure-identity azure-storage-blob azure-keyvault-secrets azure-mgmt-compute requests pyyaml pytest
pip freeze > requirements.txt
pip install -r requirements.txt
```

---

## 2. Core Data Structures & Comprehensions

| Type | Ordered | Mutable | Unique | Example |
| :--- | :---: | :---: | :---: | :--- |
| `list` | Yes | Yes | No | `fruits = ['apple', 'banana']; fruits.append('cherry')` |
| `tuple` | Yes | No | No | `point = (10, 20); x, y = point` |
| `dict` | Yes (3.7+) | Yes | Keys | `user = {'name': 'Alice', 'age': 25}; user['role'] = 'admin'` |
| `set` | No | Yes | Yes | `tags = {'dev', 'prod'}; a \| b; a & b` |

```python
# Comprehensions
squares_list = [x**2 for x in range(10) if x % 2 == 0]
squares_dict = {x: x**2 for x in range(5)}
unique_tags = {t.lower() for t in ["Dev", "dev", "Prod"]}
```

---

## 3. Control Flow & Functions

```python
# Conditionals
if x > 5:
    print("greater")
elif x == 5:
    print("equal")
else:
    print("less")

# Loops
for key, value in person.items():
    print(f"{key}: {value}")

# Functions with defaults, *args, **kwargs
def greet(name="World"):
    return f"Hello, {name}!"

def log_event(event, *args, **kwargs):
    print(event, args, kwargs)
```

---

## 4. File I/O, JSON/YAML & Exception Handling

```python
import json
import logging
import yaml

logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(message)s")

def read_file(path):
    try:
        with open(path, "r", encoding="utf-8") as f:
            return f.read()
    except FileNotFoundError as e:
        logging.error("Missing file %s: %s", path, e)
    except OSError as e:
        logging.error("I/O error on %s: %s", path, e)
    return None

# Write lines
with open("example.txt", "w", encoding="utf-8") as f:
    f.writelines(["First line\n", "Second line\n"])

# Parse JSON & YAML
data = json.loads('{"env": "prod"}')
cfg = yaml.safe_load("replicas: 3\nimage: nginx:latest\n")
```

---

## 5. Object-Oriented Programming (OOP)

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        raise NotImplementedError("Subclasses must implement speak()")


class Dog(Animal):
    species = "Canis familiaris"

    def speak(self):
        return f"{self.name} says Woof"


class Cat(Animal):
    def speak(self):
        return f"{self.name} says Meow"


def animal_sound(animal: Animal):  # Polymorphism
    print(animal.speak())


animal_sound(Dog("Buddy"))
animal_sound(Cat("Whiskers"))
```

---

## 6. Decorators & Generators

### Decorators (Function, Parameterized, Class-based, `functools.wraps`)

```python
import functools


def repeat(num_times):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for _ in range(num_times):
                result = func(*args, **kwargs)
            return result
        return wrapper
    return decorator


@repeat(num_times=3)
def greet(name):
    print(f"Hello {name}")


class CountCalls:
    def __init__(self, func):
        self.func = func
        self.num_calls = 0

    def __call__(self, *args, **kwargs):
        self.num_calls += 1
        print(f"Call {self.num_calls} of {self.func.__name__}")
        return self.func(*args, **kwargs)
```

### Generators (`yield`, `send`, `close`, `throw`)

```python
def countdown(n):
    while n > 0:
        yield n
        n -= 1

def receiver():
    try:
        while True:
            val = yield
            print(f"Received: {val}")
    except GeneratorExit:
        print("Generator closed")
```

---

## 7. Concurrency (`threading`, `multiprocessing`, `asyncio`)

- **`threading`**: Best for I/O-bound tasks (API calls, Blob Storage uploads).
- **`multiprocessing`**: Best for CPU-bound tasks (bypasses the GIL).
- **`asyncio`**: High-concurrency non-blocking I/O (`async def` / `await`).

```python
import asyncio
import multiprocessing
import threading


def worker(label):
    for i in range(3):
        print(f"{label}: {i}")


# Threading
t = threading.Thread(target=worker, args=("thread",))
t.start()
t.join()

# Multiprocessing (guard with if __name__ == "__main__":)
if __name__ == "__main__":
    p = multiprocessing.Process(target=worker, args=("proc",))
    p.start()
    p.join()


# Asyncio
async def fetch_all():
    await asyncio.sleep(0.1)
    return "done"
```

---

## 8. Azure SDK for Python Quick Patterns

Use **`DefaultAzureCredential`** (`azure-identity`) for passwordless authentication—automatically uses Managed Identity/Workload Identity in Azure or `az login` locally.

```python
import os
from azure.core.exceptions import AzureError
from azure.identity import DefaultAzureCredential
from azure.keyvault.secrets import SecretClient
from azure.mgmt.compute import ComputeManagementClient
from azure.mgmt.resource import ResourceManagementClient
from azure.servicebus import ServiceBusClient, ServiceBusMessage
from azure.storage.blob import BlobServiceClient

credential = DefaultAzureCredential()
sub_id = os.environ["AZURE_SUBSCRIPTION_ID"]

# Blob Storage (containers & blobs)
blob_svc = BlobServiceClient(account_url="https://mystorage.blob.core.windows.net", credential=credential)
blob_client = blob_svc.get_blob_client(container="my-container", blob="remote.txt")
with open("local.txt", "rb") as data:
    blob_client.upload_blob(data, overwrite=True)
for blob in blob_svc.get_container_client("my-container").list_blobs():
    print(blob.name)

# Resource Groups & VMs (azure-mgmt-resource / azure-mgmt-compute)
rg_client = ResourceManagementClient(credential, sub_id)
print([rg.name for rg in rg_client.resource_groups.list()])

compute = ComputeManagementClient(credential, sub_id)
compute.virtual_machines.begin_start("my-rg", "my-vm")
compute.virtual_machines.begin_deallocate("my-rg", "my-vm")

# Key Vault Secrets
kv = SecretClient(vault_url="https://my-vault.vault.azure.net/", credential=credential)
kv.set_secret("api-key", "super-secret")
print(kv.get_secret("api-key").value)

# Service Bus (send & receive)
with ServiceBusClient("my-ns.servicebus.windows.net", credential=credential) as sb:
    with sb.get_queue_sender("orders-queue") as sender:
        sender.send_messages(ServiceBusMessage("Hello Azure!"))
    with sb.get_queue_receiver("orders-queue", max_wait_time=5) as receiver:
        for msg in receiver:
            print(str(msg))
            receiver.complete_message(msg)
```

---

## 9. DevOps Automation Snippets (`subprocess`, `requests`, `paramiko`, `argparse`)

```python
import argparse
import subprocess
import requests

# Run shell command safely
res = subprocess.run(["kubectl", "get", "nodes"], capture_output=True, text=True, check=True)
print(res.stdout)

# HTTP REST call
resp = requests.get("https://api.github.com/zen", timeout=10)
resp.raise_for_status()

# CLI argument parsing (or use Click / Typer)
parser = argparse.ArgumentParser()
parser.add_argument("--env", default="dev")
args = parser.parse_args()
```

Key Python ecosystem tools:
- **Web/APIs**: `FastAPI`, `Django`, `Flask`
- **Data/DB**: `Pandas`, `NumPy`, `PyYAML`, `Psycopg2` (PostgreSQL), `PyMySQL`
- **DevOps/SSH/CLI**: `azure-identity`, `paramiko`, `fabric`, `requests`, `click`, `invoke`

---

## 10. Testing with `pytest`

Discoverable test files start with `test_*.py`; test functions start with `test_*`.

```python
# test_example.py
import pytest


def test_addition():
    assert 1 + 1 == 2


class TestMath:
    def test_subtraction(self):
        assert 2 - 1 == 1


@pytest.mark.slow
def test_slow_op():
    assert True
```

```bash
pytest -v                  # run all tests
pytest -m slow             # run only tests marked @pytest.mark.slow
pytest -k "addition"       # filter tests by name
```

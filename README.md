# 🌍 Terraform Variables Lab

In this lab, I learned how to **identify Terraform variable types, inspect variable definitions, index into lists, retrieve values from maps, fix invalid variable definitions, and use variables inside resource blocks**. I also practiced using variable values to configure filenames and content dynamically.

---

## 📋 Lab Overview

**Goal:**

* Understand Terraform variable types (string, bool, list, map, set, tuple, object)
* Identify invalid variable types
* Index lists and retrieve map values
* Fix incorrect variable definitions
* Use variables inside resource blocks
* Apply Terraform configuration to generate files

**Learning Outcomes:**

* Distinguish valid and invalid Terraform types
* Retrieve values from maps using square bracket notation
* Retrieve list indices
* Understand restrictions of `set(type)`
* Reference variables correctly (`var.<name>`)
* Run `terraform init`, `terraform plan`, and `terraform apply`

---

## 🛠 Step-by-Step Journey

### **Step 1: Identify Invalid Variable Type**

Invalid type:
✔️ **item**
(tuple, list, map, object are valid)

---

### **Step 2: Identify Invalid Data Type**

Invalid data type:
✔️ **array**
(list, tuple, set, map are valid)

---

### **Step 3: Find Type of Variable `number`**

Directory:

```
/root/terraform-projects/variables
```

Variable type of `number`:
✔️ **bool**

---

### **Step 4: Retrieve Map Value for Key `"slow"`**

Variable: `hard_drive`
Fetching value of `"slow"`:

```
var.hard_drive["slow"]
```

✔️ Correct syntax

---

### **Step 5: Identify List Index for `"female"`**

List:

```
["male", "female"]
```

Index of `"female"`:
✔️ **1**

---

### **Step 6: Identify Type of Variable `users`**

Type:
✔️ **set(string)**

---

### **Step 7: Identify Mistake in Variable Definition**

Problem:
✔️ **Duplicate elements inside a set**
A set must contain **unique** elements.

---

### **Step 8: Inspect Resource Blocks in `main.tf`**

Opened:

```bash
cat domain.tf
```

Saw resources referencing a Jedi theme.

---

### **Step 9: Identify Current Value for `content` in the Jedi Resource**

Value:
✔️ **Athenus**

---

### **Step 10: Replace Hardcoded Arguments with Map Values**

Updated resource block:

```hcl
resource "local_file" "jedi" {
  filename = var.jedi["filename"]
  content  = var.jedi["content"]
}
```

✔️ Uses map variable correctly
✔️ Uses `"filename"` and `"content"` as keys

---

### **Step 11: Initialize, Plan & Apply**

Commands:

```bash
terraform init
terraform plan
terraform apply
```

✔️ `init` downloaded provider
✔️ `plan` showed changes
✔️ `apply` created the file resource successfully

---

## ✅ Key Commands Summary

| Task                  | Command / Notes                         |
| --------------------- | --------------------------------------- |
| Navigate to directory | `cd /root/terraform-projects/variables` |
| Initialize Terraform  | `terraform init`                        |
| Preview changes       | `terraform plan`                        |
| Apply changes         | `terraform apply`                       |
| Retrieve map values   | `var.mapName["key"]`                    |
| Retrieve list index   | Based on order (0-based indexing)       |
| Edit `.tf` file       | `vi main.tf`                            |

---

## 💡 Notes / Tips

* Terraform uses **0-based indexing** for lists.
* Maps are accessed using **square brackets with quoted keys**.
* `set(type)` does **not** allow duplicates.
* Boolean variables (`bool`) must be lowercase true/false.
* When updating resources to use variables, always rerun **`terraform init`** if provider requirements change.
* Use variables to keep your configuration **clean, reusable, and modular**.

---

## 📌 Lab Summary

| Step                          | Status | Key Takeaways                 |
| ----------------------------- | ------ | ----------------------------- |
| Identify invalid types        | ✅      | "item" and "array" invalid    |
| Check variable definitions    | ✅      | `number` = bool               |
| Map lookup                    | ✅      | `var.hard_drive["slow"]`      |
| List index                    | ✅      | female → index 1              |
| Identify set error            | ✅      | Duplicate elements            |
| Replace hardcoded Jedi values | ✅      | Used map keys instead         |
| Apply final configuration     | ✅      | Resource created successfully |

---

## ✅ References

* [Terraform Variables Documentation](https://developer.hashicorp.com/terraform/language/values/variables)
* [Types & Type Constraints](https://developer.hashicorp.com/terraform/language/expressions/types)
* [Local File Resource](https://registry.terraform.io/providers/hashicorp/local/latest/docs/resources/file)
* [Terraform Map & List Syntax](https://developer.hashicorp.com/terraform/language/expressions/indexing)

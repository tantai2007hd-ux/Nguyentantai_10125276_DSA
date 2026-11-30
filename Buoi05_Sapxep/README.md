# Buổi 05 - Sapxep

- **Họ tên:** Nguyễn Tấn Tài 
- **MSV:** 10125276
- **Lớp:** 10125O.1

## 1. Bài đã làm
Xác định input/output
Xác định giải thuật
Viết mã giả
Viết demo cho 1 array ít nhất 5 phần tử.
Viết mã chạy được chương trình

## 2. Cách chạy
Sử dụng lệnh:
dotnet run --project Buoi01_DeQuy

## 3. mã giả
HEAPSORT(A, n)

    // Buoc 1: Tao Max Heap
    FOR i = n/2 - 1 DOWNTO 0
        HEAPIFY(A, n, i)

    // Buoc 2: Dua phan tu lon nhat ve cuoi
    FOR i = n - 1 DOWNTO 1
        HoanVi(A[0], A[i])

        // Dieu chinh lai Heap
        HEAPIFY(A, i, 0)

    RETURN A


HEAPIFY(A, n, i)

    largest = i
    left = 2*i + 1
    right = 2*i + 2

    IF left < n AND A[left] > A[largest]
        largest = left

    IF right < n AND A[right] > A[largest]
        largest = right

    IF largest != i
        HoanVi(A[i], A[largest])
        HEAPIFY(A, n, largest)
## 4. Kết quả chạy
Mang sau khi sap xep: 1 2 3 5 7 9

# numpy for datascience
## 1.Create a virtual environment
    python3 -m venv venv

## 2.Activate it:
- On macOS/Linux:
  
      source venv/bin/activate
- On Windows:

      venv\Scripts\activate
## 3.Install the required libraries
    pip install numpy matplotlib
    
# File 1: phase-1-basics.ipynb
     import numpy as np
     
## 4.Creating Arrays from Python Lists   
    # 1D Array (Vector)
    array_1d = np.array([1, 2, 3, 4, 5])
    print("1D Array:")
    print(array_1d)
    
    # 2D Array (Matrix)
    # Note the list of lists
    array_2d = np.array([[1, 2, 3], [4, 5, 6]])
    print("\n2D Array:")
    print(array_2d)

## 5.List vs. NumPy Array Operations
    # Python list multiplication (repeats elements)
    py_list = [1, 2, 3]
    print("Python List * 2:", py_list * 2)
    
    # NumPy array multiplication (element-wise)
    np_array = np.array([1, 2, 3])
    print("NumPy Array * 2:", np_array * 2)

## 6.Creating Arrays from Scratch
    # Array of zeros
    zeros_array = np.zeros((3, 4)) # (rows, columns)
    print("Zeros Array:\n", zeros_array)
    
    # Array of ones
    ones_array = np.ones((2, 3))
    print("\nOnes Array:\n", ones_array)
    
    # Array with a constant value
    full_array = np.full((2, 2), 7) # Fill a 2x2 array with the number 7
    print("\nFull Array:\n", full_array)
    
    # Array with a sequence of numbers (arange)
    sequence_array = np.arange(0, 10, 2) # Start, Stop (exclusive), Step
    print("\nSequence Array (arange):\n", sequence_array)
    
    # Array with random values
    random_array = np.random.rand(3, 3) # 3x3 array with random values between 0 and 1
    print("\nRandom Array:\n", random_array)

## 7.Array Properties
    # Let's use our 2D array from before
    array_2d = np.array([[1, 2, 3], [4, 5, 6]])
    
    print("Original Array:\n", array_2d)
    print("\nShape (.shape):", array_2d.shape)
    print("Number of Dimensions (.ndim):", array_2d.ndim)
    print("Total Elements (.size):", array_2d.size)
    print("Data Type (.dtype):", array_2d.dtype)

## 8.Array Reshaping and Transposing
    original_array = np.arange(12)
    print("Original Array:", original_array)
    
    # Reshape the array
    reshaped_array = original_array.reshape(3, 4) # 3 rows, 4 columns
    print("\nReshaped Array (3x4):\n", reshaped_array)
    
    # Flatten the array (returns a copy)
    flattened_array = reshaped_array.flatten()
    print("\nFlattened Array:", flattened_array)
    
    # Ravel the array (returns a view)
    raveled_array = reshaped_array.ravel()
    print("\nRaveled Array:", raveled_array)
    
    # Transpose the array (swap rows and columns)
    transposed_array = reshaped_array.T
    print("\nTransposed Array:\n", transposed_array)
    
# File 2: phase-2-operations.ipynb
    import numpy as np
## 9.Indexing and Slicing
    # 1D Array Slicing
    arr1 = np.arange(10) # [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
    print("Original 1D Array:", arr1)
    print("Slice from index 2 to 7:", arr1[2:7])
    print("Every second element:", arr1[::2])
    print("Last element:", arr1[-1])
    
    # 2D Array Slicing
    arr2 = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
    print("\nOriginal 2D Array:\n", arr2)
    
    # Get a specific element (row 1, column 2 -> which is 6)
    print("\nElement at [1, 2]:", arr2[1, 2])
    
    # Get an entire row (row 0)
    print("First row:", arr2[0, :])
    
    # Get an entire column (column 1)
    print("Second column:", arr2[:, 1])

## 10.Sorting
    unsorted_array = np.array([3, 1, 4, 1, 5, 9, 2, 6])
    sorted_array = np.sort(unsorted_array)
    print("Sorted Array:", sorted_array)
    
    # Sorting a 2D array
    unsorted_2d = np.array([[3, 2, 4], [1, 5, 0]])
    print("\nUnsorted 2D Array:\n", unsorted_2d)
    
    # Sort along columns (axis=0)
    print("\nSorted along columns (axis=0):\n", np.sort(unsorted_2d, axis=0))
    
    # Sort along rows (axis=1, default)
    print("\nSorted along rows (axis=1):\n", np.sort(unsorted_2d, axis=1))

## 11.Filtering with Boolean Indexing and Masks
    numbers = np.arange(1, 11)
    print("Numbers:", numbers)
    
    # Find all even numbers
    even_numbers = numbers[numbers % 2 == 0]
    print("Even Numbers:", even_numbers)
    
    # Use a mask to find numbers greater than 5
    mask = numbers > 5
    greater_than_five = numbers[mask]
    print("Numbers > 5:", greater_than_five)

## 12.Using `np.where`
    # Replace all numbers > 5 with the value -1, otherwise keep the original number
    result = np.where(numbers > 5, -1, numbers)
    print("Using np.where (replace > 5 with -1):", result)

## 13.Adding and Removing Data
    a = np.array([1, 2, 3])
    b = np.array([4, 5, 6])
    
    # Concatenate (join) two arrays
    concatenated = np.concatenate((a, b))
    print("Concatenated:", concatenated)
    
    # Stacking
    arr1 = np.array([[1, 1], [2, 2]])
    arr2 = np.array([[3, 3], [4, 4]])
    
    # Vertical stack (adds as new rows)
    vstacked = np.vstack((arr1, arr2))
    print("\nV-Stacked:\n", vstacked)
    
    # Horizontal stack (adds as new columns)
    hstacked = np.hstack((arr1, arr2))
    print("\nH-Stacked:\n", hstacked)
    
    # Deleting an element (index 2)
    deleted = np.delete(concatenated, 2)
    print("\nArray after deleting element at index 2:", deleted)
    
# File 3: phase-3-real-world-data.ipynb
    import numpy as np
    import matplotlib.pyplot as plt
    
## 14.Dataset Definition
    # Data: [RestaurantID, 2021_Sales, 2022_Sales, 2023_Sales, 2024_Sales]
    sales_data = np.array([
        [1, 150000, 180000, 220000, 250000], # Paradise Biryani
        [2, 120000, 130000, 145000, 160000], # Beijing Bites
        [3, 200000, 240000, 280000, 310000], # Pizza Hub
        [4, 80000, 95000, 110000, 125000],   # Burger Point
        [5, 180000, 210000, 190000, 230000]  # Chai Point
    ])

## 15.Data Analysis
    # Get only the sales figures (all rows, from column 1 onwards)
    sales_only = sales_data[:, 1:]
    print("Sales Figures Only:\n", sales_only)
    
    # Total sales per year (sum of each column, axis=0)
    total_sales_per_year = np.sum(sales_only, axis=0)
    print("\nTotal Sales Per Year:", total_sales_per_year)
    
    # Average sales per restaurant (mean of each row, axis=1)
    avg_sales_per_restaurant = np.mean(sales_only, axis=1)
    print("\nAverage Sales Per Restaurant:", avg_sales_per_restaurant)
    
    # Maximum sale in any single year for each restaurant (max of each row, axis=1)
    max_sale_per_restaurant = np.max(sales_only, axis=1)
    print("\nMax Sale Per Restaurant:", max_sale_per_restaurant)
    
    # Cumulative sales for each restaurant
    cumulative_sales = np.cumsum(sales_only, axis=1)
    print("\nCumulative Sales Per Restaurant:\n", cumulative_sales)

## 16.Visualization with Matplotlib
    years = np.array([2021, 2022, 2023, 2024])
    restaurant_names = ["Paradise Biryani", "Beijing Bites", "Pizza Hub", "Burger Point", "Chai Point"]
    
    plt.figure(figsize=(10, 6))
    
    for i in range(len(restaurant_names)):
        plt.plot(years, sales_data[i, 1:], marker='o', label=restaurant_names[i])
    
    plt.title("Yearly Sales per Restaurant")
    plt.xlabel("Year")
    plt.ylabel("Sales")
    plt.legend()
    plt.grid(True)
    plt.xticks(years)
    plt.show()

## 17.Broadcasting
    # Calculate monthly average sales for all years
    # The scalar value 12 is "broadcast" across the entire array
    monthly_avg_sales = sales_only / 12
    print("Monthly Average Sales:\n", monthly_avg_sales.round(2)) # Round to 2 decimal places

# File 4: phase-4-saving-loading.ipynb
Important: For this file to work, you need to first run the Python code below in your terminal to create the numpy_logo.npy file.

    # Run this in a Python terminal to create the file
    import numpy as np;a=np.zeros((100,100,3),dtype=np.float32);a[20:80,20:30,0]=0.2;a[20:80,20:30,1]=0.4;a[20:80,20:30,2]=0.6;a[20:45,30:80,0]=0.2;a[20:45,30:80,1]=0.4;a[20:45,30:80,2]=0.6;a[55:80,30:55,0]=0.2;a[55:80,30:55,1]=0.4;a[55:80,30:55,2]=0.6;a[55:80,65:80,0]=0.8;a[55:80,65:80,1]=0.2;a[55:80,65:80,2]=0.2;np.save('numpy_logo.npy',a)
 Now, create phase-4-saving-loading.ipynb in VS Code.
 
    import numpy as np
    import matplotlib.pyplot as plt

## 18.Saving and Loading Arrays
    # Create an array
    my_array = np.arange(24).reshape(4, 6)
    print("Original Array:\n", my_array)
    
    # Save the array to a file
    np.save('my_saved_array.npy', my_array)
    
    # Load the array from the file
    loaded_array = np.load('my_saved_array.npy')
    print("\nLoaded Array:\n", loaded_array)

## 19.Working with Images as Arrays
    # Load the numpy logo array you created
    try:
        logo = np.load('numpy_logo.npy')

    # Display the original logo
    plt.subplot(1, 2, 1) # 1 row, 2 columns, 1st subplot
    plt.title("Original Logo")
    plt.imshow(logo)
    plt.grid(False)

    # Create a "dark mode" version by inverting colors
    dark_logo = 1 - logo

    # Display the dark logo
    plt.subplot(1, 2, 2) # 1 row, 2 columns, 2nd subplot
    plt.title("Dark Logo")
    plt.imshow(dark_logo)
    plt.grid(False)
    
    plt.show()

    except FileNotFoundError:
        print("Error: 'numpy_logo.npy' not found.")
        print("Please run the provided command in your terminal to create it.")



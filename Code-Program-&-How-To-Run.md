▶️ How to Run the Program
gcc billing_system.c -o billing
./billing
or click this link https://www.programiz.com/online-compiler/6hbS1vr5Wqxu3
📊 Sample Output
---AI POWERED UTILITY BILLING SYSTEM (C Version) ---

Enter Previous Meter Reading: 100
Enter Current Meter Reading: 150

================================
       OFFICIAL INVOICE
==============================
Units Consumed: 50.00 kWh
Base Amount:    Ksh 790.00
VAT (16%):      Ksh 126.40
------------------------------
TOTAL PAYABLE:  Ksh 916.40
==============================
📌 Future Improvements
Add customer database
Add usage prediction (AI/ML)
Integrate graphical interface
Store billing history
💻 📄 3. Your Code (Keep As Is)

Save your exact code in:

📄 billing_system.c

#include <stdio.h>

int main() {
    float prev, current, units, totalCost;
    const float RATE = 15.80; // Cost per unit in Ksh
    const float TAX_RATE = 0.16; // 16% VAT

    printf("---AI POWERED UTILITY BILLING SYSTEM (C Version) ---\n");
    
    // 1. Get user input
    printf("Enter Previous Meter Reading: ");
    scanf("%f", &prev);
    
    printf("Enter Current Meter Reading: ");
    scanf("%f", &current);

    // 2. Perform Calculations
    units = current - prev;
    float baseAmount = units * RATE;
    float taxAmount = baseAmount * TAX_RATE;
    totalCost = baseAmount + taxAmount;

    // 3. Generate the Bill (The "Receipt")
    printf("\n================================\n");
    printf("       OFFICIAL INVOICE       \n");
    printf("==============================\n");
    printf("Units Consumed: %.2f kWh\n", units);
    printf("Base Amount:    Ksh %.2f\n", baseAmount);
    printf("VAT (16%%):      Ksh %.2f\n", taxAmount);
    printf("------------------------------\n");
    printf("TOTAL PAYABLE:  Ksh %.2f\n", totalCost);
    printf("==============================\n");

    return 0;
}
# Project: Drone Delivery Customer Billing & Profit Tracker
# Built by: Sadia
# Objective: To manage customer orders and calculate business profit per delivery.

def drone_billing_system():
    print("========================================")
    print("   DRONE LOGISTICS MANAGEMENT SYSTEM    ")
    print("========================================\n")
    
    # Simple Customer List
    registered_customers = ["Abir", "Sadia", "Tanvir", "Rahat"]
    
    # Business Rates
    base_service_fee = 10.0   # Fixed fee for every delivery ($)
    delivery_charge_per_km = 3.5  # What we charge the customer ($)
    drone_operational_cost_per_km = 0.8  # Real cost of running the drone ($)

    customer_name = input("Enter Customer Name to start delivery: ")

    if customer_name in registered_customers:
        try:
            distance = float(input(f"Enter delivery distance for {customer_name} (km): "))
            
            # --- Business Logic ---
            # Total bill for the customer
            total_bill = base_service_fee + (distance * delivery_charge_per_km)
            
            # Actual cost for the business (Fuel/Electricity + Maintenance)
            total_cost = distance * drone_operational_cost_per_km
            
            # Profit calculation
            net_profit = total_bill - total_cost
            
            print(f"\n--- Order Summary: {customer_name} ---")
            print(f"Total Distance   : {distance} km")
            print(f"Customer Bill    : ${total_bill:.2f}")
            print(f"Operational Cost : ${total_cost:.2f}")
            print("-" * 30)
            print(f"NET PROFIT       : ${net_profit:.2f}")
            print("-" * 30)
            print("Status: Drone-X1 is ready for takeoff! 🚀")
            
        except ValueError:
            print("Error: Please enter a valid number for distance.")
    else:
        print(f"Customer '{customer_name}' not found. Please register first.")

# Run the program
if __name__ == "__main__":
    drone_billing_system()

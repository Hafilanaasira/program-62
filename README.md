# program-62
def AP(m1, m2, m3):
    tot = m1 + m2 + m3
    avg = tot / 3
    per = (tot / 150) * 100
    print("Average = %0.2f  Percentage = %0.2f" % (avg, per))

def main():
    i = int(input("Enter sub1 marks out of 50 : "))
    j = int(input("Enter sub2 marks out of 50 : "))
    k = int(input("Enter sub3 marks out of 50 : "))
    AP(i, j, k)

main()
output
Enter sub1 marks out of 50 : 40
Enter sub2 marks out of 50 : 35
Enter sub3 marks out of 50 : 45
Average = 40.00  Percentage = 80.00

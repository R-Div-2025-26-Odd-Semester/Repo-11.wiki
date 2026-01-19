Electrical Components & Ratings

Component                            Quantity                          Voltage                            Current
SG90 Servo Motor                             1                                           5V                                       0.25 A
ESP32                                        1                                            5V                                       0.16 A
Ultrasonic Sensor                            1                                           5V                                       0.015 A
A4988 Motor Driver                           1                                          5V                                         0.05 A



Total Current (Main Supply)
                                                                    I​=0.25+0.16+0.015+0.05
                                                                            I=0.475 A

Power Supply Selection (Main Circuit)

Including safety margin,
                                                                                 I(required​)≈0.7A 


Torque Calculation (Flower Petal Movement)

                                                        F=m×g=0.3×9.8=2.94N
                                                    T=F×r=2.94×0.05=0.147Nm
Conversion
                                                        1Nm=10.197kg⋅cm
                                                      T=0.147×10.197=1.5kg⋅cm
Safety Factor = 2
                                                    T(required)​=1.5×2=3.0kg
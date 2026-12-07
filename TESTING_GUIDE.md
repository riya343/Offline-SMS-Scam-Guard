
1. Introduction

This document describes the testing approach for Offline SMS Scam Guard, an Android application designed to identify potentially fraudulent SMS messages using on-device machine learning.

2. Testing Objectives

- Verify accurate classification of suspicious and legitimate SMS messages.
- Validate message preprocessing and text handling.
- Check application behavior when messages are empty or contain unusual characters.
- Verify that the application works without an internet connection.
- Ensure that notifications and risk explanations work correctly.

3. Functional Test Cases

Test Case| Input| Expected Result
TC01| SMS containing suspicious links| Message is analyzed for scam indicators
TC02| Normal personal message| Message is evaluated without automatically flagging it
TC03| Empty SMS| Appropriate validation message
TC04| Hindi SMS| Text is processed correctly
TC05| Hinglish SMS| Text is processed correctly
TC06| SMS with special characters| Application handles the input safely
TC07| Message containing OTP-related words| Message is evaluated using the detection model
TC08| Long SMS| Application handles the message without crashing

4. Performance Testing

The application should be evaluated for:

- Prediction response time.
- Memory consumption.
- CPU utilization.
- Battery usage during background monitoring.
- Performance on devices with limited resources.

5. Offline Testing

1. Disable Wi-Fi and mobile data.
2. Open the application.
3. Enter a sample SMS.
4. Run the detection process.
5. Verify that the application produces a result without requiring network access.

6. Security and Privacy Testing

- Verify that SMS content is not unintentionally transmitted to external servers.
- Check application permissions.
- Ensure sensitive message information is handled responsibly.
- Verify that local processing works as intended.

7. Conclusion

This testing guide provides a structured approach to evaluating the functionality, reliability, privacy, and performance of Offline SMS Scam Guard. Actual test results should be recorded during execution.

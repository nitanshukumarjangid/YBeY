
# Flutter App - Backend API Integration Guide
## Step 1: Add HTTP Package

Add this to your `pubspec.yaml` file in the `dependencies` section:

```yaml
dependencies:
  flutter:
    sdk: flutter
  provider: ^6.0.0
  url_launcher: ^6.3.0
  http: ^1.1.0  # Add this line
```

Then run:
```bash
flutter pub get
```

## Step 2: Update RegistrationData Class

Replace the `submitRegistration()` method in your `RegistrationData` class with this:

```dart
import 'dart:convert';
import 'package:http/http.dart' as http;

void submitRegistration() async {
  if (isFormValid) {
    try {
      // For web/desktop: use localhost
      // For Android emulator: use http://10.0.2.2:5000
      // For iOS simulator: use http://localhost:5000
      // For physical device: use your computer's IP (e.g., http://192.168.1.100:5000)
      final Uri url = Uri.parse('http://localhost:5000/api/register');
      
      final response = await http.post(
        url,
        headers: <String, String>{
          'Content-Type': 'application/json; charset=UTF-8',
        },
        body: jsonEncode(<String, dynamic>{
          'username': _name,
          'email': _email,
          'password': _password,
          'confirm_password': _confirmPassword,
          'remember_me': _rememberMe,
        }),
      );

      if (response.statusCode == 200) {
        debugPrint('Registration successful!');
        debugPrint('Response: ${response.body}');
        
        // Clear the form after successful registration
        _name = '';
        _email = '';
        _password = '';
        _confirmPassword = '';
        _rememberMe = false;
        _validateForm();
        notifyListeners();
      } else {
        // Handle error
        final errorData = jsonDecode(response.body);
        debugPrint('Registration failed: ${errorData['detail']}');
        // You can show error to user here
      }
    } catch (e) {
      debugPrint('Error connecting to server: $e');
      // Handle network error
    }
  } else {
    debugPrint('Form is invalid. Cannot submit.');
  }
}
```

## Step 3: Update RegistrationPage to Show API Response

In your `RegistrationPage`, update the button's `onPressed` to show success/error messages:

```dart
ElevatedButton(
  onPressed: registrationData.isFormValid
      ? () async {
          await registrationData.submitRegistration();
          if (mounted) {
            ScaffoldMessenger.of(context).showSnackBar(
              const SnackBar(
                content: Text('Thank you! You have successfully created your YBEY account'),
                duration: Duration(seconds: 3),
              ),
            );
            // Optionally navigate back
            // Navigator.pop(context);
          }
        }
      : null,
  // ... rest of button styling
)
```

## Step 4: Update submitRegistration to Return Success Status

Modify `submitRegistration()` to return a boolean or throw exceptions:

```dart
Future<bool> submitRegistration() async {
  if (isFormValid) {
    try {
      final Uri url = Uri.parse('http://localhost:8000/api/register');
      
      final response = await http.post(
        url,
        headers: <String, String>{
          'Content-Type': 'application/json; charset=UTF-8',
        },
        body: jsonEncode(<String, dynamic>{
          'username': _name,
          'email': _email,
          'password': _password,
          'confirm_password': _confirmPassword,
          'remember_me': _rememberMe,
        }),
      );

      if (response.statusCode == 200) {
        // Clear form
        _name = '';
        _email = '';
        _password = '';
        _confirmPassword = '';
        _rememberMe = false;
        _validateForm();
        notifyListeners();
        return true;
      } else {
        final errorData = jsonDecode(response.body);
        throw Exception(errorData['detail'] ?? 'Registration failed');
      }
    } catch (e) {
      throw Exception('Error: $e');
    }
  } else {
    throw Exception('Form is invalid');
  }
}
```

Then in RegistrationPage:

```dart
onPressed: registrationData.isFormValid
    ? () async {
        try {
          final success = await registrationData.submitRegistration();
          if (success && mounted) {
            ScaffoldMessenger.of(context).showSnackBar(
              const SnackBar(
                content: Text('Thank you! Registration successful!'),
                backgroundColor: Colors.green,
                duration: Duration(seconds: 3),
              ),
            );
          }
        } catch (e) {
          if (mounted) {
            ScaffoldMessenger.of(context).showSnackBar(
              SnackBar(
                content: Text('Error: $e'),
                backgroundColor: Colors.red,
                duration: const Duration(seconds: 3),
              ),
            );
          }
        }
      }
    : null,
```

## Important Notes:

1. **URL for Different Platforms:**
   - **Web/Desktop:** `http://localhost:8000`
   - **Android Emulator:** `http://10.0.2.2:8000`
   - **iOS Simulator:** `http://localhost:8000`
   - **Physical Device:** Use your computer's IP address (e.g., `http://192.168.1.100:8000`)

2. **CORS:** The backend already has CORS enabled for all origins (for development). In production, restrict this.

3. **Error Handling:** Make sure to handle network errors gracefully.

4. **Security:** In production, use HTTPS and proper authentication tokens.


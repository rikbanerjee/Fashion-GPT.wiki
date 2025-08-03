I have an existing HTML page-frontend and backend with Gemini API that is working fine. It displays fashion analysis results in a two-column layout on desktop. I need to make two critical updates:

Make it Mobile-Responsive: On screen sizes smaller than the md breakpoint (768px), the layout must collapse into a single vertical column. The "Complementary Colors" and "Dominant Colors" cards should stack on top of each other, followed by the "Seasonal Recommendations" and "Style Suggestions" cards.

Add a Floating Chat Button:

Create a button that is fixed to the bottom of the viewport. It must always be visible, even when the user scrolls.

On desktop screens, position it in the bottom-right corner with some margin.

On mobile screens (md and smaller), the button should span the full width of the screen.

Style the button to be highly visible: use a strong background color (e.g., bg-indigo-600), white text, rounded corners, and a subtle shadow.

The button text should be "💬 Chat with Your Stylist".

Give the button a unique ID, for example, open-chat-button.

# FitArena User Manual

## Start the app

1. Install the debug APK on an Android phone.
2. Ensure the phone can reach the development FastAPI server.
3. Open FitArena.
4. Register or log in.

If the app cannot connect, verify Wi-Fi, the backend IP address and Windows Firewall.

## Complete a workout

1. Choose **Start workout**.
2. Select Squat, Push-up, Jumping Jack or Plank.
3. Review preparation instructions.
4. Tap **Enable camera**.
5. Stand in a clear, well-lit position.
6. Follow the suggested camera viewpoint.
7. Complete the movement naturally.
8. Tap the finish control and review the summary.

### Squat and push-up

- Keep the relevant joints visible.
- Use a side view where possible.
- Slow or incomplete movement may not count.

### Jumping jack

- Keep the full body visible.
- Open and close the movement consistently.

### Plank

- Use a clear side view.
- Hold with the required landmarks visible.

## Create or join a room

### Create

1. Open **Challenges**.
2. Choose **Create room**.
3. Enter a room title.
4. Copy the invitation code.

### Join

1. Open **Challenges**.
2. Choose **Join room**.
3. Enter the 10-character code.

## Start and submit

1. The room owner starts the room after at least two members join.
2. Each member completes and finishes a workout.
3. Tap **Submit to room** from the summary.
4. The member leaderboard refreshes by polling.

## Error and retry

- Registration/login failure: verify the username/password rules.
- Missing pose: move so the required joints are visible.
- Network failure: retry submission when connectivity returns.
- Room action failure: confirm room status and membership.
- Access token expiry: log in again.

## Important limitations

- Results are device-reported and are not anti-cheat proof.
- The app does not measure form quality at a scientifically validated level.
- Pose accuracy can vary with viewpoint, lighting, clothing and movement.
- The current MVP does not provide refresh-token or persistent-session recovery.
- Local HTTP is not suitable for public production use.

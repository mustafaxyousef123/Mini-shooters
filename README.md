# Mini-shooters
using UnityEngine;
using UnityEngine.SceneManagement;

public class PlayerCar : MonoBehaviour
{
    public float speed = 15f;
    public float turnSpeed = 50f;
    public float acceleration = 30f;
    public float deceleration = 20f;

    private float moveInput;
    private float turnInput;
    private Rigidbody rb;

    void Start()
    {
        rb = GetComponent<Rigidbody>();
    }

    void Update()
    {
        moveInput = Input.GetAxis("Vertical");
        turnInput = Input.GetAxis("Horizontal");
    }

    void FixedUpdate()
    {
        // Forward/backward movement
        Vector3 forwardMove = transform.forward * moveInput * acceleration;
        rb.AddForce(forwardMove);

        // Limit speed
        rb.velocity = Vector3.ClampMagnitude(rb.velocity, speed);

        // Turning
        float turn = turnInput * turnSpeed * Time.fixedDeltaTime;
        transform.Rotate(0, turn, 0);
    }

    void OnCollisionEnter(Collision col)
    {
        if (col.gameObject.CompareTag("Bot"))
        {
            Debug.Log("Crashed!");
            SceneManager.LoadScene(SceneManager.GetActiveScene().name);
        }
    }
}

public class BotCar : MonoBehaviour
{
    public Transform[] waypoints;
    public float speed = 10f;
    private int currentWaypoint = 0;

    void Update()
    {
        if (waypoints.Length == 0) return;

        // Move towards waypoint
        Vector3 target = waypoints[currentWaypoint].position;
        Vector3 moveDir = (target - transform.position).normalized;
        transform.position += moveDir * speed * Time.deltaTime;

        // Rotate smoothly towards waypoint
        Quaternion rot = Quaternion.LookRotation(moveDir);
        transform.rotation = Quaternion.Slerp(transform.rotation, rot, Time.deltaTime * 2);

        // Check if close to waypoint
        if (Vector3.Distance(transform.position, target) < 2f)
        {
            currentWaypoint = (currentWaypoint + 1) % waypoints.Length;
        }
    }
}

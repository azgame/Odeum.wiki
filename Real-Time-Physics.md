Rigidbody component for kinematic movements with other inclusions such as inertia tensors and orientation. Collision detection for spheres, boxes, and complex colliders (utilizing the GJK and EPA algorithms). Collision response for simple objects.


```c++

PhysicsTestScene::PhysicsTestScene()
{
	go1 = new GameObject();
	go1->AddComponent<Rigidbody>();
	go1->GetComponent<Rigidbody>()->SetPosition(Vector4(-0.2f, 0.0f, 0.0f, 1.0f));
	go1->GetComponent<Rigidbody>()->SetMass(1.0f);
	go1->GetComponent<Rigidbody>()->SetRotation(Vector4(1.0f, 0.0f, 1.0f, 1.0f), 20.0f);
	go1->GetComponent<Rigidbody>()->SetScale(Vector4(0.5f, 0.5, 0.5, 1.0f));
	go1->GetComponent<Rigidbody>()->SetVelocity(Vector4(0.0f, 0.5f, 0.0f, 1.0f));

	go1->AddComponent<RenderComponent>();
	go1->GetComponent<RenderComponent>()->LoadShape(ShapeTypes::CubeShape, Colour(0.4, 0.7, 0.7));
	go1->AddComponent<ComplexCollider>(); // defaulted to box 
	
	go2 = new GameObject();
	go2->AddComponent<Rigidbody>();
	go2->GetComponent<Rigidbody>()->SetPosition(Vector4(1.5f, 7.0f, 0.0f, 1.0f));
	go2->GetComponent<Rigidbody>()->SetMass(1.0f);
	go2->GetComponent<Rigidbody>()->SetRotation(Vector4(1.0f, 0.0f, 1.0f, 1.0f), -45.0f);
	go2->GetComponent<Rigidbody>()->SetRadius(1.3f);
	go2->GetComponent<Rigidbody>()->SetScale(Vector4(0.5f, 0.5, 0.5, 1.0f));
	go2->GetComponent<Rigidbody>()->SetVelocity(Vector4(0.0f, -0.5f, 0.0f, 1.0f));
	go2->GetComponent<Rigidbody>()->SetAngularVelocity(Vector4(0.0f, 1.0f, 0.0f, 0.0f), 0.0005f);
	go2->AddComponent<RenderComponent>();
	go2->GetComponent<RenderComponent>()->LoadShape(ShapeTypes::CubeShape, Colour(0.7, 0.4, 0.7));
	go2->AddComponent<ComplexCollider>();	
}

void PhysicsTestScene::Update(const float deltaTime_)
{
	if (CollisionDetection::GJKCollisionDetection(go1->GetComponent<ComplexCollider>(), go2->GetComponent<ComplexCollider>(), simplex))
	{
		std::cout << "COLLISION!" << std::endl;
		CollisionHandler::GetInstance()->GJKCollisionResponse(go1->GetComponent<ComplexCollider>(), go2->GetComponent<ComplexCollider>(), simplex);
	}
}

```

[Return](https://github.com/azgame/Odeum/wiki)
```ts
import { makeEndpoint } from "express-zod-endpoint"

export const RegisterSchema = z.object({
    name: NameSchema,
    email: EmailSchema,
    password: PasswordSchema,
})

export const register = makeEndpoint(
    {
        body: RegisterSchema,
    },
    async (req, res, next) => {
        try {
            const { user, accessToken, refreshToken } =
                await authService.register(req.body)

            // ...
        } catch (error) {
            next(error)
        }
    },
)

const authRouter = Router()

authRouter.post("/register", register)
```

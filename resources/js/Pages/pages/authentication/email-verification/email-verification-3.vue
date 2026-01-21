<template>
    <div class="account-page">
        <div class="account-content">
            <div class="login-wrapper login-new">
                <div class="login-content user-login">
                    <div class="login-logo">
                        <img src="@/assets/img/logo.png" alt="img" />
                        <Link href="/dashboard" class="login-logo logo-white">
                            <img src="@/assets/img/logo-white.png" alt="" />
                        </Link>
                    </div>
                    <div class="login-userset">
                        <Link href="/dashboard" class="login-logo logo-white">
                            <img src="@/assets/img/logo-white.png" alt="" />
                        </Link>
                        <div class="login-userheading text-center">
                            <h3>Verify Your Email</h3>
                            <h4 class="verfy-mail-content">
                                We've sent a link to your email
                                ter4@example.com. Please follow the link inside
                                to continue
                            </h4>
                        </div>
                        <div class="signinform text-center">
                            <h4>
                                Didn't receive an email?
                                <a
                                    href="javascript:void(0);"
                                    class="hover-a resend"
                                    >Resend Link</a
                                >
                            </h4>
                        </div>
                        <div class="form-login">
                            <Link class="btn btn-login" to="/dashboard"
                                >Skip Now</Link
                            >
                        </div>
                    </div>
                </div>
                <div
                    class="my-4 d-flex justify-content-center align-items-center copyright-text"
                >
                    <p>
                        Copyright &copy;
                        {{ new Date().getFullYear() }} DreamsPOS. All rights
                        reserved
                    </p>
                </div>
            </div>
        </div>
    </div>
</template>

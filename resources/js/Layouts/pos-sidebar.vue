<template>
    <div class="sidebar" id="sidebar">
        <div class="sidebar-inner slimscroll">
            <perfect-scrollbar
                class="scroll-area"
                :settings="settings"
                @ps-scroll-y="scrollHanle"
            >
                <div id="sidebar-menu" class="sidebar-menu">
                    <user-menu></user-menu>
                </div>
            </perfect-scrollbar>
        </div>
    </div>
    <collapsed-sidebar></collapsed-sidebar>
    <horizontal-sidebar></horizontal-sidebar>
</template>

<script>
import { PerfectScrollbar } from "vue3-perfect-scrollbar";
import "vue3-perfect-scrollbar/dist/vue3-perfect-scrollbar.css";
import UserMenu from "./user-menu.vue";
// import CollapsedSidebar from "@/Layouts/collapsed-sidebar.vue";
// import HorizontalSidebar from "@/Layouts/horizontal-sidebar.vue";

export default {
    components: {
        PerfectScrollbar,
        UserMenu,
        // CollapsedSidebar,
        // HorizontalSidebar,
    },
    data() {
        return {
            settings: {
                suppressScrollX: true,
            },
        };
    },
    methods: {
        scrollHanle() {},
    },
};
</script>

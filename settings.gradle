#include <android_native_app_glue.h>
#include <android/log.h>
#include <vulkan/vulkan.h>
#include <vulkan/vulkan_android.h>
#include <vector>
#include <cmath>
#include <ctime>
#include <cstdlib>

#define LOG(...) __android_log_print(ANDROID_LOG_INFO, "NEON", __VA_ARGS__)
#define VK(x) do { VkResult r_ = (x); if (r_ != VK_SUCCESS) { \
    LOG("Vulkan xeta %d: %s", (int)r_, #x); abort(); } } while (0)

struct Renderer {
    bool ready = false;
    VkInstance inst = VK_NULL_HANDLE;
    VkSurfaceKHR surf = VK_NULL_HANDLE;
    VkPhysicalDevice phys = VK_NULL_HANDLE;
    VkDevice dev = VK_NULL_HANDLE;
    VkQueue queue = VK_NULL_HANDLE;
    uint32_t qfam = 0;
    VkSwapchainKHR sc = VK_NULL_HANDLE;
    std::vector<VkImage> images;
    VkCommandPool pool = VK_NULL_HANDLE;
    VkCommandBuffer cmd = VK_NULL_HANDLE;
    VkSemaphore semA = VK_NULL_HANDLE, semR = VK_NULL_HANDLE;
    VkFence fence = VK_NULL_HANDLE;

    void init(ANativeWindow* win) {
        VkApplicationInfo app{VK_STRUCTURE_TYPE_APPLICATION_INFO};
        app.pApplicationName = "NEON";
        app.apiVersion = VK_API_VERSION_1_1;
        const char* iext[] = {"VK_KHR_surface", "VK_KHR_android_surface"};
        VkInstanceCreateInfo ici{VK_STRUCTURE_TYPE_INSTANCE_CREATE_INFO};
        ici.pApplicationInfo = &app;
        ici.enabledExtensionCount = 2;
        ici.ppEnabledExtensionNames = iext;
        VK(vkCreateInstance(&ici, nullptr, &inst));

        VkAndroidSurfaceCreateInfoKHR sci{VK_STRUCTURE_TYPE_ANDROID_SURFACE_CREATE_INFO_KHR};
        sci.window = win;
        VK(vkCreateAndroidSurfaceKHR(inst, &sci, nullptr, &surf));

        uint32_t n = 0;
        vkEnumeratePhysicalDevices(inst, &n, nullptr);
        std::vector<VkPhysicalDevice> pds(n);
        vkEnumeratePhysicalDevices(inst, &n, pds.data());
        phys = pds[0];

        vkGetPhysicalDeviceQueueFamilyProperties(phys, &n, nullptr);
        std::vector<VkQueueFamilyProperties> qf(n);
        vkGetPhysicalDeviceQueueFamilyProperties(phys, &n, qf.data());
        for (uint32_t i = 0; i < n; i++) {
            VkBool32 sup = VK_FALSE;
            vkGetPhysicalDeviceSurfaceSupportKHR(phys, i, surf, &sup);
            if ((qf[i].queueFlags & VK_QUEUE_GRAPHICS_BIT) && sup) { qfam = i; break; }
        }

        float pr = 1.0f;
        VkDeviceQueueCreateInfo qci{VK_STRUCTURE_TYPE_DEVICE_QUEUE_CREATE_INFO};
        qci.queueFamilyIndex = qfam;
        qci.queueCount = 1;
        qci.pQueuePriorities = &pr;
        const char* dext[] = {"VK_KHR_swapchain"};
        VkDeviceCreateInfo dci{VK_STRUCTURE_TYPE_DEVICE_CREATE_INFO};
        dci.queueCreateInfoCount = 1;
        dci.pQueueCreateInfos = &qci;
        dci.enabledExtensionCount = 1;
        dci.ppEnabledExtensionNames = dext;
        VK(vkCreateDevice(phys, &dci, nullptr, &dev));
        vkGetDeviceQueue(dev, qfam, 0, &queue);

        VkSurfaceCapabilitiesKHR caps;
        VK(vkGetPhysicalDeviceSurfaceCapabilitiesKHR(phys, surf, &caps));
        uint32_t fn = 0;
        vkGetPhysicalDeviceSurfaceFormatsKHR(phys, surf, &fn, nullptr);
        std::vector<VkSurfaceFormatKHR> fmts(fn);
        vkGetPhysicalDeviceSurfaceFormatsKHR(phys, surf, &fn, fmts.data());

        uint32_t cnt = caps.minImageCount + 1;
        if (caps.maxImageCount && cnt > caps.maxImageCount) cnt = caps.maxImageCount;
        VkCompositeAlphaFlagBitsKHR alpha = VK_COMPOSITE_ALPHA_OPAQUE_BIT_KHR;
        if (!(caps.supportedCompositeAlpha & alpha)) alpha = VK_COMPOSITE_ALPHA_INHERIT_BIT_KHR;

        VkSwapchainCreateInfoKHR sc_ci{VK_STRUCTURE_TYPE_SWAPCHAIN_CREATE_INFO_KHR};
        sc_ci.surface = surf;
        sc_ci.minImageCount = cnt;
        sc_ci.imageFormat = fmts[0].format;
        sc_ci.imageColorSpace = fmts[0].colorSpace;
        sc_ci.imageExtent = caps.currentExtent;
        sc_ci.imageArrayLayers = 1;
        sc_ci.imageUsage = VK_IMAGE_USAGE_COLOR_ATTACHMENT_BIT | VK_IMAGE_USAGE_TRANSFER_DST_BIT;
        sc_ci.imageSharingMode = VK_SHARING_MODE_EXCLUSIVE;
        sc_ci.preTransform = caps.currentTransform;
        sc_ci.compositeAlpha = alpha;
        sc_ci.presentMode = VK_PRESENT_MODE_FIFO_KHR;
        sc_ci.clipped = VK_TRUE;
        VK(vkCreateSwapchainKHR(dev, &sc_ci, nullptr, &sc));

        uint32_t ic = 0;
        vkGetSwapchainImagesKHR(dev, sc, &ic, nullptr);
        images.resize(ic);
        vkGetSwapchainImagesKHR(dev, sc, &ic, images.data());

        VkCommandPoolCreateInfo pci{VK_STRUCTURE_TYPE_COMMAND_POOL_CREATE_INFO};
        pci.flags = VK_COMMAND_POOL_CREATE_RESET_COMMAND_BUFFER_BIT;
        pci.queueFamilyIndex = qfam;
        VK(vkCreateCommandPool(dev, &pci, nullptr, &pool));
        VkCommandBufferAllocateInfo cai{VK_STRUCTURE_TYPE_COMMAND_BUFFER_ALLOCATE_INFO};
        cai.commandPool = pool;
        cai.level = VK_COMMAND_BUFFER_LEVEL_PRIMARY;
        cai.commandBufferCount = 1;
        VK(vkAllocateCommandBuffers(dev, &cai, &cmd));

        VkSemaphoreCreateInfo si{VK_STRUCTURE_TYPE_SEMAPHORE_CREATE_INFO};
        VK(vkCreateSemaphore(dev, &si, nullptr, &semA));
        VK(vkCreateSemaphore(dev, &si, nullptr, &semR));
        VkFenceCreateInfo fi{VK_STRUCTURE_TYPE_FENCE_CREATE_INFO};
        fi.flags = VK_FENCE_CREATE_SIGNALED_BIT;
        VK(vkCreateFence(dev, &fi, nullptr, &fence));

        ready = true;
        LOG("NEON Engine 0.1: Vulkan hazirdir (%u x %u)",
            caps.currentExtent.width, caps.currentExtent.height);
    }

    void barrier(VkImage img, VkImageLayout from, VkImageLayout to,
                 VkPipelineStageFlags s0, VkPipelineStageFlags s1,
                 VkAccessFlags a0, VkAccessFlags a1) {
        VkImageMemoryBarrier b{VK_STRUCTURE_TYPE_IMAGE_MEMORY_BARRIER};
        b.oldLayout = from;
        b.newLayout = to;
        b.srcAccessMask = a0;
        b.dstAccessMask = a1;
        b.srcQueueFamilyIndex = VK_QUEUE_FAMILY_IGNORED;
        b.dstQueueFamilyIndex = VK_QUEUE_FAMILY_IGNORED;
        b.image = img;
        b.subresourceRange = {VK_IMAGE_ASPECT_COLOR_BIT, 0, 1, 0, 1};
        vkCmdPipelineBarrier(cmd, s0, s1, 0, 0, nullptr, 0, nullptr, 1, &b);
    }

    void frame() {
        vkWaitForFences(dev, 1, &fence, VK_TRUE, UINT64_MAX);
        uint32_t idx = 0;
        VkResult r = vkAcquireNextImageKHR(dev, sc, UINT64_MAX, semA, VK_NULL_HANDLE, &idx);
        if (r != VK_SUCCESS && r != VK_SUBOPTIMAL_KHR) return;
        vkResetFences(dev, 1, &fence);

        timespec ts;
        clock_gettime(CLOCK_MONOTONIC, &ts);
        float t = ts.tv_sec + ts.tv_nsec * 1e-9f;
        VkClearColorValue col;
        col.float32[0] = 0.5f + 0.5f * sinf(t * 1.0f);
        col.float32[1] = 0.5f + 0.5f * sinf(t * 1.3f + 2.0f);
        col.float32[2] = 0.5f + 0.5f * sinf(t * 1.7f + 4.0f);
        col.float32[3] = 1.0f;

        vkResetCommandBuffer(cmd, 0);
        VkCommandBufferBeginInfo bi{VK_STRUCTURE_TYPE_COMMAND_BUFFER_BEGIN_INFO};
        bi.flags = VK_COMMAND_BUFFER_USAGE_ONE_TIME_SUBMIT_BIT;
        vkBeginCommandBuffer(cmd, &bi);
        barrier(images[idx], VK_IMAGE_LAYOUT_UNDEFINED, VK_IMAGE_LAYOUT_TRANSFER_DST_OPTIMAL,
                VK_PIPELINE_STAGE_TOP_OF_PIPE_BIT, VK_PIPELINE_STAGE_TRANSFER_BIT,
                0, VK_ACCESS_TRANSFER_WRITE_BIT);
        VkImageSubresourceRange range{VK_IMAGE_ASPECT_COLOR_BIT, 0, 1, 0, 1};
        vkCmdClearColorImage(cmd, images[idx], VK_IMAGE_LAYOUT_TRANSFER_DST_OPTIMAL, &col, 1, &range);
        barrier(images[idx], VK_IMAGE_LAYOUT_TRANSFER_DST_OPTIMAL, VK_IMAGE_LAYOUT_PRESENT_SRC_KHR,
                VK_PIPELINE_STAGE_TRANSFER_BIT, VK_PIPELINE_STAGE_BOTTOM_OF_PIPE_BIT,
                VK_ACCESS_TRANSFER_WRITE_BIT, 0);
        vkEndCommandBuffer(cmd);

        VkPipelineStageFlags wait = VK_PIPELINE_STAGE_TRANSFER_BIT;
        VkSubmitInfo sub{VK_STRUCTURE_TYPE_SUBMIT_INFO};
        sub.waitSemaphoreCount = 1;
        sub.pWaitSemaphores = &semA;
        sub.pWaitDstStageMask = &wait;
        sub.commandBufferCount = 1;
        sub.pCommandBuffers = &cmd;
        sub.signalSemaphoreCount = 1;
        sub.pSignalSemaphores = &semR;
        VK(vkQueueSubmit(queue, 1, &sub, fence));

        VkPresentInfoKHR pi{VK_STRUCTURE_TYPE_PRESENT_INFO_KHR};
        pi.waitSemaphoreCount = 1;
        pi.pWaitSemaphores = &semR;
        pi.swapchainCount = 1;
        pi.pSwapchains = &sc;
        pi.pImageIndices = &idx;
        vkQueuePresentKHR(queue, &pi);
    }

    void destroy() {
        if (!ready) return;
        ready = false;
        vkDeviceWaitIdle(dev);
        vkDestroyFence(dev, fence, nullptr);
        vkDestroySemaphore(dev, semA, nullptr);
        vkDestroySemaphore(dev, semR, nullptr);
        vkDestroyCommandPool(dev, pool, nullptr);
        vkDestroySwapchainKHR(dev, sc, nullptr);
        vkDestroyDevice(dev, nullptr);
        vkDestroySurfaceKHR(inst, surf, nullptr);
        vkDestroyInstance(inst, nullptr);
        images.clear();
    }
};

static void onCmd(android_app* a, int32_t cmd) {
    Renderer* R = (Renderer*)a->userData;
    if (cmd == APP_CMD_INIT_WINDOW && a->window) R->init(a->window);
    else if (cmd == APP_CMD_TERM_WINDOW) R->destroy();
}

void android_main(android_app* app) {
    static Renderer R;
    app->userData = &R;
    app->onAppCmd = onCmd;
    while (!app->destroyRequested) {
        int ev;
        android_poll_source* src;
        while (ALooper_pollOnce(R.ready ? 0 : -1, nullptr, &ev, (void**)&src) >= 0) {
            if (src) src->process(app, src);
            if (app->destroyRequested) break;
        }
        if (R.ready) R.frame();
    }
    R.destroy();
}
